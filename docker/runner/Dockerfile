FROM ghcr.io/aglio-xyz/aglio-runner:latest

# Pre-create the Nix directory (avoids needing sudo)
RUN mkdir -m 0755 -p /nix && chown root:root /nix

# Create Nix config BEFORE installation
# build-users-group = (empty) -> Nix builds as root without a nixbld group
RUN mkdir -p /etc/nix && \
    echo "build-users-group =" > /etc/nix/nix.conf && \
    echo "experimental-features = nix-command flakes" >> /etc/nix/nix.conf && \
    echo "sandbox = false" >> /etc/nix/nix.conf

# Install Nix in single-user mode (without sudo)
RUN sh -c 'curl -L https://nixos.org/nix/install | sh -s -- --no-daemon'

# Add Nix to PATH
ENV PATH="/root/.nix-profile/bin:${PATH}"

# Keep the working directory and command expected by Aglio
WORKDIR /workspace
CMD ["sleep", "infinity"]
