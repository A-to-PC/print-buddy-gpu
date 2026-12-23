docker/
Dockerfile - builds the image
docker-compose.yml - builds and runs it
docker-compose.gpu.yml - adds an NVIDIA GPU for AI detection (see below)
entrypoint.sh - first-start setup (settings, box ID, remote access, AI model), then Printer Buddy

Start (from the printer-buddy folder)
docker compose -f docker/docker-compose.yml up -d --build

Build choices (put in front of the command)
PB_CHANNEL=stable (default) or nightly
PB_AI=off (default), lite, basic or heavy (on the CPU unless PB_GPU=on)
PB_GPU=off (default) or on - AI detection on an NVIDIA GPU (basic and heavy)
PB_NOTIFY=basic (default) or advanced
PB_NIGHTLY=ui,notify,timelapse - any of these from nightly while the rest follow PB_CHANNEL
Printer Buddy itself is built from the branch you have checked out.

Settings (in docker-compose.yml under environment)
PORT=8081 - another port
PB_REMOTE=on - share links that work from anywhere; off removes the tunnel
SCAN_SUBNETS=192.168.1.0/24 - the network to scan for printers

Your printers, settings, box ID, tunnel key and AI model are kept in data/.

Update (use the same build choices as before)
git pull
docker compose -f docker/docker-compose.yml build --no-cache
docker compose -f docker/docker-compose.yml up -d

NVIDIA GPU
The host needs the NVIDIA driver and the NVIDIA container toolkit; check with
docker run --rm --gpus all ubuntu nvidia-smi
Then start with the GPU file as well (it builds heavy with PB_GPU=on):
docker compose -f docker/docker-compose.yml -f docker/docker-compose.gpu.yml up -d --build
The log says "AI: loaded model ... on GPU (CUDA)" when the GPU is used, "on CPU" when it isn't.
CUDA and cuDNN come with the image (about 5.6 GB), so nothing else goes on the host.
Tested working on an RTX 2060 SUPER: 15 ms a check (heavy), 113 ms on the CPU. GTX 10xx (Pascal) cards
do not run it on the GPU yet; when the GPU can't run the model, the AI uses the CPU instead.
Without docker compose: docker build -f docker/Dockerfile --build-arg PB_AI=heavy --build-arg PB_GPU=on -t printer-buddy .
and run it with --gpus all (or --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all), --network host and -v <folder>:/data.
