# Audio Pipeline Container

A container that runs a Python script to process a data pipeline.

## Setup

Assumnes that you'll be using a virtual environment.

```bash
python -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

## Trying it Out

```bash
export CE_DATA='{"bucket":"cos-audio-pipeline","endpoint":"","key":"recording.wav","notification":{"bucket_name":"cos-audio-pipeline","content_type":"audio/wav","event_type":"Object:Write","format":"2.0","object_etag":"05d6e696201875989374328581e931a5","object_length":"1368144","object_name":"recording.wav","request_id":"1bf44dbf-8fa7-4d7f-a5c2-21593c3640e9","request_time":"2026-02-12T08:33:16.595Z"},"operation":"Object:Write"}'

python src/main.py
```

## Build the container image

You need to make sure that you use a multiarch builder, as IBM CodeEngine will complain unless your image uses `linux/amd64` as the architecture. The easiest way to get around this is to your the `docker buildx build` command. A script `build-image.sh` can be used for this purpose. It pushes the resulting `jamespeechly/audiopipeline` image to the Docker repository. From here it can be used by Code Engine.

### Versioning the image

The version of the application is set in the `_version.py` file. It's recommended that you tag releases when you increment this file, for example:

```bash
git tag v1.0.5
git push --all-tags
```
