FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt update && apt install -y \
    python3 \
    python3-pip \
    openssh-client \
    ansible \
    curl \
    bash

WORKDIR /root

COPY id_rsa /root/.ssh/id_rsa
RUN chmod 600 /root/.ssh/id_rsa
COPY inventory.ini  /root/inventory.ini
COPY ansible.cfg /root/ansible.cfg
COPY playbook.yml /root/playbook.yml

CMD ["bash"]

