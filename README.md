# Electric Motor Process Simulation

A C# and WCF client/server project for the Process Virtualization course at FTN Novi Sad. It replays permanent magnet synchronous motor (PMSM) measurements to simulate a stream of industrial telemetry.

## Implementation

- A console client reads and parses CSV samples.
- A WCF service starts a transfer session, receives samples and closes the session.
- Validation and WCF fault contracts handle malformed or invalid measurements.
- The service raises transfer and warning events and stores session data.

| Module | Role |
| --- | --- |
| Client | CSV reader, configuration and WCF client |
| Service | Host, sample validation and session storage |
| Common | Contracts, data models and fault types |

## Run locally

Requires Windows, Visual Studio and .NET Framework 4.8. Open elektromotor.sln, build and start the service host first. Then start the client. Adjust the CSV path and service endpoint in the App.config files if needed.

## Dataset and design

- [Electric Motor Temperature dataset](https://www.kaggle.com/datasets/wkirgsn/electric-motor-temperature)
- [Project diagram](dijagram_vp.jpeg)

The repository includes a CSV sample in Client/Data. Developed as a university team project.
