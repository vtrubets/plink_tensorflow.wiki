I decided to use VM Box + Vagrant + Singularity. This should make it relatively easy to run on my machine, LISA and potentially GCloud if we get that far.

## Building the singularity image

## Connecting to the singularity image using vagrant

### Binging a folder to the Singularity VM
This is necessary to make data available to the singularity VM.

http://singularity.lbl.gov/docs-mount
`$ singularity shell -B {local_source}:{vm_target} {image_file}' 