FROM jellyfin/jellyfin:latest

ARG LIBMALI_URL=https://github.com/JeffyCN/mirrors/raw/libmali/lib/aarch64-linux-gnu/libmali-valhall-g610-g13p0-gbm.so
ARG LIBMALI=libmali-valhall-g610-g13p0-gbm.so
ARG LIB_DIR=/usr/lib/aarch64-linux-gnu

# Install OpenCL ICD loader, download Mali blob, create symlinks, register ICD
RUN apt-get update \
    && apt-get install -y --no-install-recommends ocl-icd-libopencl1 \
    && rm -rf /var/lib/apt/lists/* \
    && curl -fSL -o ${LIB_DIR}/${LIBMALI} ${LIBMALI_URL} \
    && cd ${LIB_DIR} \
    && ln -sf ${LIBMALI} libmali.so.1 \
    && ln -sf libmali.so.1 libmali.so \
    && ln -sf libmali.so.1 libMaliOpenCL.so \
    && ln -sf libmali.so.1 libOpenCL.so.1 \
    && ln -sf libOpenCL.so.1 libOpenCL.so \
    && ln -sf libmali.so.1 libGLESv2.so.2 \
    && ln -sf libGLESv2.so.2 libGLESv2.so \
    && ln -sf libmali.so.1 libEGL.so.1 \
    && ln -sf libEGL.so.1 libEGL.so \
    && ln -sf libmali.so.1 libgbm.so.1 \
    && ln -sf libgbm.so.1 libgbm.so \
    && mkdir -p /etc/OpenCL/vendors \
    && echo "libMaliOpenCL.so" > /etc/OpenCL/vendors/mali.icd \
    && ldconfig
