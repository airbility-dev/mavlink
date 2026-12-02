## Custom messages

| name                | id  | field type  | field name        | units |
| ------------------- | --- | ----------- | ----------------- | ----- |
| TILT_ANGLE_SETPOINT | 513 | uint32_t    | time_boot_ms      | ms    |
|                     |     | float       | tilt_fl           | deg   |
|                     |     | float       | tilt_fr           | deg   |
|                     |     | float       | tilt_rl           | deg   |
|                     |     | float       | tilt_rr           | deg   |
| TILT_STATUS         | 514 | uint32_t    | time_boot_ms      | ms    |
|                     |     | uint16_t[4] | realtime_tick     |       |
|                     |     | uint8_t[4]  | error_status      |       |
|                     |     | float[4]    | angle             | deg   |
|                     |     | float[4]    | angular_vel       | deg/s |
|                     |     | float[4]    | voltage           | V     |
|                     |     | int32_t[4]  | current           | mA    |
|                     |     | float[4]    | temperature       | degC  |
|CONTROL_SURFACE_CMD  | 515 | uint32_t    | time_boot_ms      | ms    |
|                     |     | float       | left_aileron      | deg   |
|                     |     | float       | right_aileron     | deg   |
|                     |     | float       | left_ruddervator  | deg   |
|                     |     | float       | right_ruddervator | deg   |
| APPROACH_PATH       | 516 | uint64_t    | time_usec         | us    |
|                     |     | int32_t     | vehicle_lat       | degE7 |
|                     |     | int32_t     | vehicle_lon       | degE7 |
|                     |     | float       | vehicle_alt       | m     |
|                     |     | int32_t     | aim_lat           | degE7 |
|                     |     | int32_t     | aim_lon           | degE7 |
|                     |     | float       | aim_alt           | m     |
|                     |     | int32_t     | trail_lat         | degE7 |
|                     |     | int32_t     | trail_lon         | degE7 |
|                     |     | float       | trail_alt         | m     |
|                     |     | float       | course            | rad   |


