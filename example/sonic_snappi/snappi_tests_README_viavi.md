# SONiC testbed management infrastructure

> The snappi tests run against **Ixia (IxNetwork)**,and **Viavi TestCenter**(**STC**) traffic generators. Steps that differ per generator are marked **[Ixia]** or **[Viavi TestCenter]**. Viavi TestCenter (STC) is reached through the snappi/OTG gRPC API server, so no IxNetwork-specific settings apply. Platform-specific notes for the **Supermicro SSE-T8164** are in the last two sections.

- The SONiC testbed consists of multiple interrelated configuration files that are difficult and error-prone edit manually.
- They are not frequently modified and only handful of persons like owners/admin has authority to modify them. But creating the initial setup or retrieving a broken setup is more challenging task for them.
- User scripts runs inside the docker container loads and access these files, and if the container is corrupted or crashed these files will be lost and will be difficult to get back easily. This will be challenging time for the user who doesn’t have the knowledge of interrelationship of the files.

# So how do we onboard engineer to write tests?

- Keep the testbed files in the separate repository outside the SONiC docker image.
- Provision the engineers to keep the code in their local machine and mount them while loading the docker container. So, code will be in the local directory and won’t get lost if the container is wrecked.
- Give the engineer a script to build the testbed from the stored files in the repository.

# Workflows

Please look into the [basic docker commands to create the sonic-mgmt environment](DockerCommands.md).
Please make sure that you have loaded the sonic docker image to be executed using docker load command.
`sudo docker load -i docker-sonic-mgmt`

### Setting up sonic-mgmt docker container.

- Get sonic-mgmt container from https://sonicdev-microsoft.azurecr.io:443/docker-sonic-mgmt:latest
  - Ex: docker pull sonicdev-microsoft.azurecr.io:443/docker-sonic-mgmt:latest
- load the docker image such that it mounts sonic-mgmt inside the container (recommended).
  - <i> Make sure the path is matching the criteria</i>
  - sudo docker run -itd --name sonic --privileged -v /home/ubuntu/sonic-mgmt/:/sonic-mgmt  docker-sonic-mgmt
  - if no mount is required then run the command "sudo docker run -it --name sonic docker-sonic-mgmt" (optional)
- By default sonic-mgmt comes with latest snappi and snappi_ixnetwork packages.
- Changing default username and passwords of DUT:
  - `ansible/group_vars/snappi-sonic/secrets.yml`

# Steps for Running snappi-tests Using sonic-mgmt Framework

## Step 1: Configure Device Inventory

**File:** `~/sonic-mgmt/ansible/files/sonic_snappi-sonic_devices.csv`

- Define all testbed components:
  - `snappi-sonic` → traffic generator chassis (Ixia chassis, or Viavi TestCenter chassis)
  - `sonic-s6100-dut1` & `sonic-s6100-dut2` → DUTs. Specify correct hwsku
  - `snappi-sonic-api-serv` → Ixia API server **[Ixia]** (not needed for Viavi TestCenter when the API server address is given as `tg_api_server` in `testbed.yaml`)
  - **[Viavi TestCenter]** Example: DUT `sonic-s6100-dut1` (`10.220.50.6/32`) and chassis `snappi-sonic` (`10.220.50.48/32`); the chassis management IP must not carry a CIDR prefix in the fanout data used by the tests.

## Step 2: Configure Link Mapping

**File:** `~/sonic-mgmt/ansible/files/sonic_snappi-sonic_links.csv`

- For each link:
  - `StartPort` → DUT interface
  - `EndPort` → Ixia card and port, or Viavi TestCenter slot/port
  - Specify correct `speed` and `mode`
  - Define links for both DUTs if running multidut cases

## Step 3: Update snappi-sonic Testbed Configuration

**File:** `~/sonic-mgmt/ansible/snappi-sonic`

- Provide:
  - DUT IPs under `sonic-s6100-dut1` and `sonic-s6100-dut2`
  - Chassis IP under `snappi-sonic`. **[Ixia]** modify os from "snappi" to "ixia"; os=ixia. **[Viavi TestCenter]** keep os=snappi and list the chassis in a `[snappi_chassis]` group
  - Ixia API server IP under `snappi-sonic-ptf`

## Step 4: Verify DUT HWSKU Support

**File:** `~/sonic-mgmt/ansible/module_utils/port_utils.py`

- Ensure your DUT’s `hwsku` is defined (e.g. `Supermicro_sse_t8164` needs a sequential single-lane map of 64 ports × 8 lanes; without it the generic every-4th-port fallback is used and `conn_graph_facts` fails with "Did not find port for 'Ethernet1'")
- Add the `hwsku` if it’s missing

## Step 5: Changing default DUT username and password

**File:** `~/sonic-mgmt/ansible/group_vars/snappi-sonic/secrets.yml`

## Step 6: Changing default IxNetwork api server credentials and rest port

**File:** `~/sonic-mgmt/ansible/group_vars/snappi-sonic/snappi-sonic.yml`

## Step 7: Provide all necessary information in testbed.yaml file.

**File:** `~/sonic-mgmt/ansible/testbed.yaml`

- **[Viavi TestCenter]** Provide the DUT list, `ptf_ip` and `tg_api_server` (API server `<ip>:50051`, gRPC). Use `--skip-yang` instead of the deprecated `--skip_yang_validation`.
- The `ptf_image_name` of a Viavi/Spirent setup contains `docker-stc-api-server`; the framework uses this to recognise TGEN testbeds (it skips interface-up and YANG checks when restoring config after a test, because the generator session is already closed).

## Step 8: Export Environment Variables

**Run inside** `~/sonic-mgmt/tests`:

- export ANSIBLE_CONFIG=../ansible
- export ANSIBLE_LIBRARY=../ansible

## Step 9: Run Pretest Script

**File:** `test_pretest.py`\
**Location:** `~/sonic-mgmt/tests`

Run the following command to execute the pretest:

- python3 -m pytest --inventory ../ansible/snappi-sonic --host-pattern sonic-s6100-dut1 --testbed vms-snappi-sonic --testbed_file ../ansible/testbed.yaml --show-capture=stdout --log-cli-level info --showlocals -ra --allow_recover --skip_sanity --disable_memory_utilization --disable_loganalyzer --topology tgen,any test_pretest.py

⚠️ **Note:** In above command host-pattern is used for single dut. If all the dut's specified under `~/sonic-mgmt/ansible/files/sonic_snappi-sonic_devices.csv` needs to be used, then pass the host-pattern as "all"

## Step 10: Verify Pretest Output

**File:** `~/sonic-mgmt/tests/metadata/vms-snappi-sonic.json`

After running the pretest (`test_pretest.py`), verify the generated output:

- Ensure the interfaces (part for the test) listed in `vms-snappi-sonic.json` have:

  - `admin_state: up`
  - `oper_state: up`

- All other interfaces (not part of the test) should be:

  - `admin_state: down`
  - `oper_state: down`

✅ This step confirms that the test interfaces are correctly brought up and ready for the traffic tests.

## Step 11: Check Priority Mapping Files

**Directory:** `~/sonic-mgmt/tests/priority`

Verify the following three JSON files are correctly populated with traffic priorities:

- **`vms-snappi-sonic-all.json`**

  - Should include all priorities used for data traffic:
    ```text
    0, 1, 2, 3, 4, 5, 6
    ```
  - ❗ Priority `7` is excluded as it is reserved for control/management plane.

- **`vms-snappi-sonic-lossless.json`**

  - Should contain priorities:
    ```text
    3, 4
    ```

- **`vms-snappi-sonic-lossy.json`**

  - Should contain priorities:
    ```text
    0, 1, 2, 5, 6
    ```

⚠️ **Note:** These files control which priorities are treated as lossless vs lossy. Ensure they align with your QoS and traffic testing requirements. Also, make sure that you have enough permissions for creating those files. If not, it will not be able to create those files.

## Step 12: Configure Minigraph on DUT

**File:** `/etc/sonic/minigraph.xml`

Make sure the DUT is properly configured using the `minigraph.xml` file:

- Include all interfaces that will be used in the test
- Use **interface alias names** for each interface
- Assign appropriate **IP addresses** to each interface
- Ensure the configuration matches your test setup:
  - If testing over **VLANs (Layer 2)**, ensure VLAN interfaces and members are correctly defined
  - If testing over **L3 interfaces**, confirm IP addressing and routing are in place

✅ This ensures the DUT interfaces are correctly initialized before running tests.

- If minigraph file doesn't exist, then create the minigraph file by running "./testbed-cli.sh -t testbed.yaml deploy-mg vms-snappi-sonic snappi-sonic password.txt -vvvv" under "~/sonic-mgmt/ansible".
- create a file "password.txt" and write any word.
- Before generating the minigraph file, assign ip addresses to the interfaces which will be used in the test and save it to config_db.json file. (If already ip addresses are assigned to those interfaces, then there is no need to configure the ip addresses again).

## Step 13: If fanout speed modes are used

- 🔄 Update the port naming convention as per the new format:
  - **Old Format:** `CardX/PortY`
  - **New Format:** `PortX.Y`

📌 Ensure your testbed and configuration files reflect this naming convention if you're using the fanout mode.

## Step 14: Custom Ixia API Server Credentials **[Ixia]**

By default, the Ixia API server uses `admin/admin`.

To use custom credentials:

- Edit `~/sonic-mgmt/tests/common/snappi_fixtures.py`
- Uncomment and update these lines:

api.\_username = "your_username"
api.\_password = "your_password"

**[Viavi TestCenter]** No credentials are required for the gRPC API server. The snappi API request timeout is 1200 s (`request_timeout` in `snappi_fixtures.py`) for long-running calls.

## ⚠️ Additional Requirement: Configure PFC, ECN, and PFCWD on DUT

Before running **RDMA-related tests** (e.g., PFC, ECN, PFCWD), ensure the following configurations are already applied on the DUT:

- ✅ **PFC (Priority Flow Control)** configuration is preconfigured
- ✅ **ECN (Explicit Congestion Notification)** is enabled
- ✅ **PFCWD (PFC Watchdog)** is enabled by default

🛠️ The PFCWD configuration should be present in the DUT’s `config_db.json` file to ensure it is active on boot.

The PFC TX queue-group size (8, or 4 on e.g. high-speed **AresOne** port modes) is auto-detected from the connected tgen ports — no configuration is needed. To pin the value explicitly (or on a tgen where detection is unavailable, e.g. a non-IxNetwork OTG backend), set the per-testbed override in `~/sonic-mgmt/tests/snappi_tests/variables.override.yml`:

```yaml
<testbed_name>:
  pfcQueueGroupSize: 4
```

The override takes precedence over auto-detection. The test log states which source decided the value. (Editing `pfcQueueGroupSize` in `tests/common/snappi_tests/variables.py` no longer has any effect.)

## Running the test

- Run Single-Dut case
  - python3 -m pytest --inventory ../ansible/snappi-sonic --host-pattern sonic-s6100-dut1 --testbed vms-snappi-sonic --testbed_file ../ansible/testbed.yaml --show-capture=stdout --log-cli-level info --showlocals -ra --allow_recover --skip_sanity --disable_loganalyzer snappi_tests/rdma/test_name.py
- Run Multi-Dut case
  - python3 -m pytest --inventory ../ansible/snappi-sonic --host-pattern all --testbed vms-snappi-sonic-multidut --testbed_file ../ansible/testbed.yaml --show-capture=stdout --log-cli-level info --showlocals -ra --allow_recover --skip_sanity --disable_loganalyzer snappi_tests/rdma/test_name.py
- Provide the test case path correctly in above run commands.
- Test script or code will remain intact even if docker image is destroyed unintentionally by keeping the code in the (mounted) local directory.

## Configuring DUT and Ixia Ports for BGP Tests

When running **BGP test cases**, the following fields will be used to configure the **DUT** and **Ixia ports**:

- **`dut_ip_start`**: Specifies the starting IP address for the DUT interface.
- **`snappi_ip_start`**: Specifies the starting IP address for the Ixia interface.

These fields will allow proper mapping and configuration of DUT and Ixia ports during BGP testing to ensure seamless traffic flow.

## Viavi TestCenter (STC) notes

- Viavi TestCenter is accessed through the snappi/OTG gRPC backend (`GrpcApi`). IxNetwork-only features are not available, so tests guard them with `hasattr(api, '_ixnetwork')` (CRC check, port statistics views, SaveConfig).
- Use a **single DSCP value per flow**; passing a list of DSCP values makes STC fail to create the TableModifier.
- Each port supports **one duration mode** (fixed packets or time). For the PFCWD all-to-all test, `pfcwd_a2a_stc_helper.py` uses fixed packets/pps and a software-timed pause storm, because the storm packet count is ignored. Generator calls are wrapped in timeouts and flows are always stopped in a `finally` block.
- **RoCEv2:** only the `write` opcode is supported for RC connections; each sender's QPs are mirrored onto its receive peer, Rx return QPs must be numbered consecutively, and lossless DSCPs are pinned (Q3 → 26, Q4 → 34). `message_fail` is populated only on newer STC/OTG builds.
- At 400G/800G the generator over-delivers frames after ramp-down (about 6–7 %, up to ~17 % on short flows), so packet-count checks use a speed-scaled tolerance.
- Ports of a mixed-speed fanout (for example 100G and 800G) need the `snappi_testbed_config_multi_speed` fixture.

## Supermicro SSE-T8164 (Enterprise SONiC 4.5.1) notes

| Area | Behaviour on this platform | What the tests do |
|---|---|---|
| `config reload -f` | Rejected (rc=2) | Run without `-f` |
| `config apply-patch` | Command missing | YANG validation skipped |
| `macsec`, Cisco `show platform npu voq queue_counters` | Commands missing | Guarded; ECN counters read from `COUNTERS_DB` |
| PFCWD poll / detect / restore | Not written to `config_db` by `pfcwd start_default` | Fall back to 200 ms with a warning |
| `config_db_version_registry.json` | Missing | Created before reboot / reload |
| BGP (frrcfgd) | Needs `local_asn`, `DEVICE_METADATA.bgp_asn`, `default|<ip>` neighbor keys, string ASN, `BGP_NEIGHBOR_AF`, `ebgp_requires_policy=false`; Loopback0 IP entries stall intfmgrd | Applied by `bgp_test_gap_helper.py` |
| Packet trimming | No switch-trimming feature | Asymmetric trimming test cannot pass (platform limitation) |

## Common troubleshooting

- **Fixture or port errors at setup** – check the hwsku entry in `port_utils.py` and the chassis entry in the inventory.
- **Teardown ERROR after passing tests** – the generator session closed before config restore; make sure the testbed is detected as TGEN (`ptf_image_name`).
- **Packet loss reported with Tx == Rx at 400G/800G** – expected generator overshoot; use the speed-adjusted tolerance helpers.
- **BGP up but no routes** – check `local_asn`, VRF-qualified neighbor keys and `ebgp_requires_policy`.
- **"No such command"** – the platform lacks the feature; add a guard or fallback rather than failing the test.
- A full symptom / cause / fix list is in the *Snappi Testcase Troubleshooting Guide – Supermicro SSE-T8164*.
