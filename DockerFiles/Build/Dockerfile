FROM --platform=linux/amd64 ubuntu:22.04

# The following 2 lines are added to avoid hanging the container creation. 
# See <https://grigorkh.medium.com/fix-tzdata-hangs-docker-image-build-cdb52cc3360d>
ENV TZ=Europe/Brussels
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

RUN apt-get update && apt-get install -y \
    bison flex gettext texinfo libncurses5-dev locales \
    libncursesw5-dev gperf automake libtool pkg-config \
    build-essential genromfs libgmp-dev libmpc-dev \
    libmpfr-dev libisl-dev binutils-dev libelf-dev git \
    libexpat-dev gcc-multilib g++-multilib picocom \
    u-boot-tools util-linux kconfig-frontends sudo \
    gcc-arm-none-eabi binutils-arm-none-eabi \
    python3.10 python3-distutils python3-pip python3-apt \
    xxd srecord sed clang-15 zip \
    rsync curl wget ca-certificates cmake ninja-build

#
#   The .NET 10 Mono runtime needs CMake 3.26 or later; Ubuntu 22.04 has 3.22.
#   pip installs a newer one in /usr/local/bin, which comes first on PATH.
#
RUN pip3 install "cmake>=3.26"

RUN groupadd -g 1000 dev \
        && useradd -u 1000 -g dev -d /home/dev dev \
        && mkdir /home/dev \
        && chown -R dev:dev /home/dev

RUN sudo ln -s /usr/bin/clang-15 /usr/bin/clang

# The following 3 lines allow the 'dev' user to run sudo (password is "dev"). 
# Useful when later on packages need to be installed that are missing.
RUN usermod -aG sudo dev
SHELL ["/bin/bash", "-o", "pipefail", "-c"]
RUN echo 'dev:dev' | chpasswd

#
#   Now for some stuff required by the Mono build system.
#
RUN ln -s /usr/bin/sed /usr/local/bin/gsed \
        && ln -s /usr/bin/python3 /usr/bin/python
# RUN curl https://bootstrap.pypa.io/pip/2.7/get-pip.py --output get-pip.py \
#         && python get-pip.py \
#         && pip install jinja2 -v \
#         && rm get-pip.py \
#         && export PYTHONPATH=/usr/local/lib/python2.7/dist-packages:/usr/lib/python2.7/dist-packages

RUN pip3 install jinja2

# RUN alias python='python3'

RUN locale-gen en_US.UTF-8

ENV LANG=en_US.UTF-8

#
#   The build is run with --user "$(id -u):$(id -g)" so that the output files
#   are owned by the host user.  That UID usually has no passwd entry in the
#   image (501 on macOS, 1001 on GitHub runners) which leaves HOME as "/" and
#   breaks git config --global.  Provide a HOME that any UID can write to.
#
RUN mkdir -p /home/build && chmod 1777 /home/build
ENV HOME=/home/build

USER dev

WORKDIR /home/dev
