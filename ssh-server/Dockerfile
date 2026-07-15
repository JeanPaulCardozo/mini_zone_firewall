FROM alpine:3.20

RUN apk add --no-cache openssh iproute2 \
    && ssh-keygen -A \
    && mkdir -p /run/sshd

CMD ["sh","-c","route add -net 172.20.0.0 netmask 255.255.255.0 gw 172.21.0.10 && exec /usr/sbin/sshd -D -e -o PasswordAuthentication=no -o PermitRootLogin=no"]