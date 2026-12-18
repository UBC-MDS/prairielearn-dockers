# Use the base python image provided by MDS
FROM ubcmds/base-python:150754e

# Switch to root to install otter
USER root

# Define otter version (and dependencies if needed)
ENV PYTHON_PACKAGES="otter-grader<=7.0.0"

# Install otter
RUN pip install --no-cache-dir $PYTHON_PACKAGES

# Switch to jovyan to launch Jupyter
USER jovyan

# End otter python image
