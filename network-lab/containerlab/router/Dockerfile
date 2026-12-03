FROM ghcr.io/srl-labs/network-multitool:v0.9.0

USER root

# Explicit dependencies for routed networking and firewall enforcement.
RUN apk add --no-cache iptables iproute2

# Ensure the required firewall executable exists during image build.
RUN iptables --version
