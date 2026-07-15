FROM alpine:3.20

RUN apk add --no-cache nftables iproute2 ulogd \
    && mkdir -p /var/log/ulog

CMD ["sh","-c","nft -f /etc/nftables/firewall.nft && exec ulogd -c /etc/ulogd.conf"]