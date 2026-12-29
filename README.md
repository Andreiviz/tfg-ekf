# In-flight benchmark: model-aided EKF vs ArduPilot EKF3

Does adding a dynamics model to an EKF improve a quadcopter's state estimate?
Over [N] flights, the model-aided EKF changed position RMSE by XX % and
velocity RMSE by XX % compared with EKF3.

<!-- [![Flight test](docs/img/cover.jpg)](https://youtu.be/[id])

## My contribution

The model-aided EKF was designed by [teammate]. I designed the test maneuvers,
flew them, and built the evaluation pipeline that compares both filters on the
same sensor data.

## Results

| Metric | EKF3 | Model-aided EKF |
| --- | --- | --- |
| Position RMSE (m) | XX | XX |
| Velocity RMSE (m/s) | XX | XX |
| Attitude difference between filters (deg) | XX | XX |
| Mean NIS (expected: XX) | XX | XX |

Ground truth: PPK GNSS (u-blox ZED-F9P), independent of both filters.

## How it works

1. Fly repeatable maneuvers with LOG_REPLAY enabled.
2. Run the model-aided EKF on the same log EKF3 used.
3. Align clocks and reference frames.
4. Compute RMSE and consistency (NEES, NIS), and plot.

## Run it

    git clone git@github.com:[user]/tfg-ekf.git
    cd tfg-ekf
    python -m venv .venv && source .venv/bin/activate
    pip install -r requirements.txt
    python run.py data/sample_sitl.csv

## Repository layout

    sitl/      MAVLink scripts for the maneuvers
    filters/   learning filters: linear KF and attitude EKF
    eval/      load, align, metrics, plots
    tests/     unit tests
    docs/      maneuver plan, IMU-to-EKF3 walkthrough, figures

## Limitations

- No ground truth for attitude: only the difference between filters.
- [Wind, number of flights, one airframe]
