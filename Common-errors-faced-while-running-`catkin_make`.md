### 1. Linking error

![image](https://cloud.githubusercontent.com/assets/3668034/21961999/cf3364dc-db3e-11e6-8e9e-0e64ca45dd5e.png)

**Obtained by:** Removing `blob` from [11398bb2/vision_stack/task_marker/CMakeLists.txt#L31](https://github.com/auviitkgp/kraken_3.0/blob/11398bb2c157e1b2daa594ecc5695e4b9f09e5e2/vision_stack/task_marker/CMakeLists.txt#L31)

**Fixed by:** Adding the appropriate library to the `target_link_libraries` call of the appropriate executable in `CMakeLists.txt` file.

### 2. The CPP / Python code of a message file not found