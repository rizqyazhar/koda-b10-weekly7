FROM ubuntu:24.04

ARG SSH_USER
ARG SSH_PUBLIC_KEY

RUN apt-get update && apt-get install openssh-server -y

RUN mkdir -p /var/run/sshd

RUN useradd -ms /bin/bash "${SSH_USER}"

RUN mkdir -p /home/${SSH_USER}/.ssh && echo "${SSH_PUBLIC_KEY}" > /home/${SSH_USER}/.ssh/authorized_keys && chmod 700 /home/${SSH_USER}/.ssh && chmod 600 /home/${SSH_USER}/.ssh/authorized_keys && chown -R ${SSH_USER}:${SSH_USER} /home/${SSH_USER}/.ssh

RUN sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config && sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config && sed -i 's/^#\?PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config

EXPOSE 22

CMD [ "/usr/sbin/sshd", "-D", "-e" ]