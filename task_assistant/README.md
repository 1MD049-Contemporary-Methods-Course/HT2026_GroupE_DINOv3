# HT2026 Group E: V-JEPA 2 on Ray-Ban Meta

A task assistant for smart glasses. An Android app relays the Ray-Ban Meta camera and on-glasses speech to a laptop over Wi-Fi. On the laptop, **V-JEPA 2** recognizes what you are doing now and anticipates what comes next. **Qwen2.5-VL** turns that into a short grounded summary and answers spoken questions, using the last ~30 s of video as memory.

```
Ray-Ban Meta ──BT/Wi-Fi──▶ Android phone (GlassesRelay) ──HTTP :8080──▶ laptop (guide.py)
                           camera → MJPEG, speech → transcript
```

## Repository layout

| Path | What it is |
|---|---|
| `android/` | **GlassesRelay** app (Kotlin, Compose, Meta Wearables Device Access Toolkit) |
| `laptop/guide.py` | The assistant: V-JEPA 2 + Qwen2.5-VL |
| `laptop/record.py` | MJPEG client used by `guide.py`; can also be run on its own to record the stream |
| `requirements.txt` | Python dependencies |

## 1. Phone app

Requirements: Android 12+, the Meta AI app with **Developer Mode** enabled, and paired glasses.

1. Open `android/` in Android Studio and run the `app` configuration. Alternatively, run `./gradlew installDebug`.
2. In the app, tap **Connect to Meta AI**, grant the camera permission, then **Start streaming**.
3. The app shows an address such as `http://192.168.x.y:8080`. The phone and laptop must be on the same network.

In Developer Mode, the Meta application ID and client token default to `0`. To use real values, set `mwdat_application_id` and `mwdat_client_token` in `android/local.properties`.

The app serves `/` (browser viewer), `/stream` (MJPEG), `/snapshot.jpg`, `/status` (JSON) and `/transcript` (latest speech transcript, cleared when read).

## 2. Laptop

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt          # on an NVIDIA GPU, also: pip install bitsandbytes

cd laptop
python guide.py 192.168.0.105 --context "a kitchen"   # phone IP
python guide.py 0                                      # laptop webcam, for testing without glasses
```

Run `python guide.py --help` for all options. Press `Esc` to quit.

On first run, V-JEPA 2 (`facebook/vjepa2-vitl-fpc16-256-ssv2`) and Qwen2.5-VL-3B are downloaded from Hugging Face. On CPU, V-JEPA runs int8-quantized. Qwen is only practical on a GPU.

To save the raw stream (JPEG frames + `frames.csv` with timestamps): `python record.py <phone-ip> --seconds 60 --mp4`.

## Limitations

- Audio streaming and IMU data from the glasses are not used.
- Some phone vendors kill background apps. If the stream stops when the screen is off, set the app's battery usage to *Unrestricted*.
