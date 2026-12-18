# Use the base image provided by MDS
FROM ubcmds/otter-python:db4a1a6

# Define additional packages that are specific to this course
ENV PYTHON_PACKAGES="scipy torch torchvision torchaudio torch-summary"

# Install the pre-defined Python packages
RUN pip install --no-cache-dir $PYTHON_PACKAGES

# End course image
