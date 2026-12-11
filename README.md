# Free Fall Tower

Raises the carriage to the upper sensor, descends quickly, then slows for the approach to the lower sensor.

[Free Fall Tower on mini-fair](https://mini-fair.com/en/model/free-fall-tower/)

[Building instructions](https://mini-fair.com/wp-content/uploads/2025/10/Anleitung_free_fall.pdf) · [Wiring diagram](https://mini-fair.com/wp-content/uploads/2025/10/Free_Fall_schaltplan.pdf) · [STL files on Cults3D](https://cults3d.com/en/3d-model/game/3d-printable-free-fall-tower-model-h0)

## Build and upload

1. Copy [`free_fall.ino`](free_fall.ino) into a folder named `free_fall` and open it in the Arduino IDE.
2. In Boards Manager, install the package for the board specified in the wiring diagram. Select your board and serial port under **Tools**.
3. Click **Verify** and then **Upload**. Leave the motor supply disconnected during upload.

## Pin assignments

These are the pin numbers used by the sketch. Use the model documentation for the power supply and complete wiring.

| Arduino pin | Connection |
| --- | --- |
| D9 | Motor driver enable (PWM) |
| D10, D11 | Motor driver direction inputs |
| D8, D7 | Upper and lower sensors, active HIGH |

## Configuration

`max_up_speed`, `max_down_speed`, `min_down_speed` and `falling_time` set the lift and descent profile. The sketch waits for a sensor after moving, so verify both sensors before connecting the lift to the drive.

## License

The original mini-fair firmware and repository documentation are covered by the [MIT License](LICENSE). See [third-party notices](THIRD_PARTY_LICENSES.md) for the Arduino platform. Downloadable model files follow the terms on their own listing.
