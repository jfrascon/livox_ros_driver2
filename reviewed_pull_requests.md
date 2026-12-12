# Reviewed pull requests

Upstream pull requests reviewed for this fork as of 2026-12-11. A PR that does not appear here has not been reviewed in this pass.

| Status | Meaning |
| --- | --- |
| `merged` | Integrated into `main`. |
| `skipped` | Reviewed and deliberately left out of the fork. |
| `revisit` | Reviewed, with a specific reason to take another look later. |

- [#46](https://github.com/Livox-SDK/livox_ros_driver2/pull/46) (**merged**): Unifies the ROS 1 and ROS 2 package manifests and removes `build.sh`. The build uses the ROS environment to select the appropriate configuration.
- [#51](https://github.com/Livox-SDK/livox_ros_driver2/pull/51) (**merged**): Removes the unused Boost lookup and linkage from the driver build.
- [#69](https://github.com/Livox-SDK/livox_ros_driver2/pull/69) (**merged**): Corrects the time interval between LiDAR points by dividing the packet time span by the number of gaps between points.
- [#81](https://github.com/Livox-SDK/livox_ros_driver2/pull/81) (**skipped**): Replaces ROS 1 launch examples in the README table with ROS 2 filenames. It drops valid ROS 1 examples and lists two mixed-LiDAR launch files that do not exist.
- [#85](https://github.com/Livox-SDK/livox_ros_driver2/pull/85) (**skipped**): Adds a shared frame for the point cloud and IMU of each LiDAR via JSON and proposes a different SDK build setup. The fork proposal in #271 configures separate `lidar_frame_id` and `imu_frame_id` values per device.
- [#89](https://github.com/Livox-SDK/livox_ros_driver2/pull/89) (**skipped**): Resolves example launch configuration paths from the installed package share. Projects can already pass their own JSON through `user_config_path` in their launch files.
- [#100](https://github.com/Livox-SDK/livox_ros_driver2/pull/100) (**skipped**): Uses the node-wide `frame_id` parameter for IMU messages. The fork proposal in #271 assigns the IMU frame separately for each LiDAR through the JSON.
- [#105](https://github.com/Livox-SDK/livox_ros_driver2/pull/105) (**skipped**): Reorganizes ROS 2 builds and launch files, removes ROS 1 examples, and requires the `livox_sdk2` ROS package. The build already works on Jazzy with #46. The explicit `pcl_conversions` lookup is available separately in #245.
- [#119](https://github.com/Livox-SDK/livox_ros_driver2/pull/119) (**skipped**): Adds JSON nicknames for topics, changes shared topic names, and changes shutdown behavior. With `multi_topic=1`, projects can remap the existing per-IP point-cloud and IMU topics.
- [#164](https://github.com/Livox-SDK/livox_ros_driver2/pull/164) (**skipped**): Adds a namespace argument to a Mid-360 launch example. Each project can set the node namespace in its own launch file.
- [#172](https://github.com/Livox-SDK/livox_ros_driver2/pull/172) (**skipped**): Adapts RapidJSON for Clang on macOS and hardcodes a `.dylib` SDK lookup. The fork targets Linux with Jazzy, where the SDK uses a `.so`.
- [#178](https://github.com/Livox-SDK/livox_ros_driver2/pull/178) (**skipped**): Renames the package and custom message namespace to `livox_ros_driver2_ed` and adds Velodyne-format point-cloud code. The fork keeps the existing package and message interfaces.
- [#179](https://github.com/Livox-SDK/livox_ros_driver2/pull/179) (**skipped**): Vendors Livox-SDK2 v1.2.5 and changes installation, builds, launch files, and driver code across 274 files. The fork keeps Livox-SDK2 as an external dependency.
- [#180](https://github.com/Livox-SDK/livox_ros_driver2/pull/180) (**skipped**): Adds a Jazzy-specific build flow. The fork already builds on Jazzy with the environment-based configuration introduced by #46.
- [#209](https://github.com/Livox-SDK/livox_ros_driver2/pull/209) (**skipped**): Rotates gyroscope and accelerometer measurements using the LiDAR extrinsics while leaving the IMU header unchanged. The fork will keep IMU measurements in the physical IMU frame and label them with `imu_frame_id`. If the point cloud is expressed in a different frame, the deskew or SLAM consumer uses the transform between that cloud frame and the physical IMU frame, supplied through TF or estimator configuration.
- [#219](https://github.com/Livox-SDK/livox_ros_driver2/pull/219) (**merged**): Lets CMake find the Livox-SDK2 shared library by name without hardcoding the platform-specific extension.
- [#239](https://github.com/Livox-SDK/livox_ros_driver2/pull/239) (**skipped**): Adds locking around IMU extrinsics and related data as a follow-up to #209. Closed upstream without merging on 2026-12-11. No reason was given in the discussion.
- [#242](https://github.com/Livox-SDK/livox_ros_driver2/pull/242) (**skipped**): Moves ROS 1 node parameters into the private namespace. The fork is currently focused on ROS 2 Jazzy.
- [#243](https://github.com/Livox-SDK/livox_ros_driver2/pull/243) (**skipped**): Changes the Mid-360 network JSON and sets the device to sampling on incoming IMU or point-cloud data. The tested SDK (`c0796f0`) rejects the proposed `host_ip` array. The official base already handles the case in which no settings need confirmation.
- [#244](https://github.com/Livox-SDK/livox_ros_driver2/pull/244) (**skipped**): Adds a ROS 2 node that converts Livox CustomMsg messages into PointCloud2. This would fit in a separate utilities package that depends on the driver message definitions.
- [#245](https://github.com/Livox-SDK/livox_ros_driver2/pull/245) (**merged**): Adds an explicit CMake lookup for `pcl_conversions` in ROS 2 builds. Verified the lookup and build on Jazzy.
- [#249](https://github.com/Livox-SDK/livox_ros_driver2/pull/249) (**skipped**): Revises #85 and moves the shared per-device frame into JSON. The fork proposal in #271 covers per-device configuration with separate point-cloud and IMU frames.
- [#250](https://github.com/Livox-SDK/livox_ros_driver2/pull/250) (**skipped**): Documents how to use Livox IMU data with a specific ROS 2 state estimator that also consumes GPS and wheel odometry. The guide is specific to an application and the fork keeps its README focused on the driver.
- [#264](https://github.com/Livox-SDK/livox_ros_driver2/pull/264) (**revisit**): Changes how synchronized point-cloud publication selects time slots. It can mark a slot before meeting the minimum point span and then skip the slot even when more data arrives. Revisit if the slot handling is corrected or can be evaluated against a synchronized Mid-360 recording.
- [#269](https://github.com/Livox-SDK/livox_ros_driver2/pull/269) (**revisit**): Corrects per-point timestamps. The author closed it upstream as a duplicate of #69 and moved the measurements there. Revisit those measurements if further timestamp validation is needed.

## Per-device frame contribution

[PR #271](https://github.com/Livox-SDK/livox_ros_driver2/pull/271) is included in `develop`. It uses `lidar_frame_id` and `imu_frame_id` as separate fields in each entry of the JSON `lidar_configs` array. The first names the frame in which the published point cloud is expressed. The second names the physical IMU frame and does not change the measured values.
