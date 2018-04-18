I decided to use VM Box + Vagrant + Singularity. This should make it relatively easy to run in a wide variety of environments (especially LISA).

## Building the singularity image

## Connecting to the Singularity image using vagrant

### Binding a folder to the Singularity VM
This is necessary to make data available to the singularity VM.

[Relevant Singularity docs](http://singularity.lbl.gov/docs-mount)

`$ singularity shell -B {local_source}:{vm_target} {image_file}`