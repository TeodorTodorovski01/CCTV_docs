# CCTV on Raspberry Pi 4: manual and load measurements

**Прирачник за употреба на CCTV систем базиран на Raspberry Pi платформа**

A low-cost video surveillance system on a Raspberry Pi 4 Model B (8 GB) with USB or network (phone) cameras and
[MotionEye](https://github.com/motioneye-project/motioneye). This repository holds the user manual (in Macedonian)
and the measurements we made to find how many cameras, at which resolution and frame rate, one Pi 4 can handle.

Authors: Теодор Тодоровски, Лазар Стојановски, Никола Трифунов, Виктор Димовски (Skopje, 2026).

## What is here

| Folder | Contents |
|---|---|
| [`docs/`](docs/) | The manual: `CCTV_Raspberry_Pi_manual_MK.docx` (a PDF copy is attached to each release). Covers MotionEye, hardware, RealVNC remote access, finding the Pi with Nmap, maintenance and recommendations. |
| [`scripts/pi_logger.py`](scripts/pi_logger.py) | The logger used for the final runs: CPU (total and per core), RAM, temperature, clock, throttling, network down/up and an estimated power draw, once per second. Test settings go in its CONFIG section and are written as `#` lines at the top of the CSV. |
| [`scripts/data_collector.py`](scripts/data_collector.py) | Extended collector for 1–4 network cameras (RTSP/HTTP): adds frame loss, capture latency, swap, iowait, disk and interrupt counts. `--mock` runs it with a local webcam. |
| [`scripts/drafts/`](scripts/drafts/) | Earlier versions of the loggers, kept for reference. |
| [`data/final_runs/`](data/final_runs/) | The final measurements: 480p and 720p at 15 and 30 fps, 1080p at 15 fps, each with 1 and 2 cameras, streamed over UDP. File name = `<resolution>_<fps>_<cameras>_udp<date>_<time>.csv`. |
| [`data/runs/`](data/runs/) | Other runs made while setting up (stress, network and long tests). |
| [`data/early_tests/`](data/early_tests/) | First tests (July 2026). |

## CSV format (final runs)

A few `#` header lines with the test settings (start time, number of cameras, notes), then one row per second:

```
timestamp, cpu_total_pct, cpu_core0_pct … cpu_core3_pct, ram_pct, ram_used_mb, ram_total_mb,
cpu_temp_c, cpu_freq_mhz, throttled, net_down_mbps, net_up_mbps, power_est_w
```

`power_est_w` is estimated from CPU load and clock speed (the Pi 4 has no power sensor). It is not a measurement.
Load the files with `pandas.read_csv(path, comment='#')`.

## Run the logger

On the Pi (Raspberry Pi OS):

```bash
pip3 install psutil
python3 scripts/pi_logger.py                       # set the test settings in its CONFIG section first

pip3 install psutil opencv-python
python3 scripts/data_collector.py --cameras <camera-url> --target-resolution 1280x720 \
        --target-fps 30 --motion-label static --duration-min 30 --output run.csv
```

## Note

Logins for the system are not in this repository. Keep them in a private place.
