FROM eclipse-temurin:27.0.1.0-jre@sha256:acfb350b50e707addf3dcbb47f7052d1882d1e5f1670ce838a9c7838d82d4fe5

WORKDIR /app

RUN apt update && apt install -y openssh-server && \
    apt clean && \
    rm -rf /var/lib/apt/lists/*

ARG GROUP_NAME=deployer
ARG USER_NAME=deployer
RUN groupadd -r ${GROUP_NAME} && useradd -r -g ${GROUP_NAME} -m -s /bin/bash ${USER_NAME} \
    && mkdir -p /home/${USER_NAME}/.ssh /var/run/sshd \
    && chown -R ${USER_NAME}:${GROUP_NAME} /home/${USER_NAME}

RUN chown -R ${USER_NAME}:${GROUP_NAME} /app
