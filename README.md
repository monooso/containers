# Containers
Custom container files, for use with Podman and Distrobox.

## Usage
Create a custom image using the desired container file. Use that image as the basis for your distrobox.

For example:

```sh
# Create the custom base image
podman image build -tag devbox:latest --file ./dev/Containerfile

# Create the distroboxes
distrobox create --image devbox:latest --name some-project
distrobox create --image devbox:latest --name some-other-project
```
