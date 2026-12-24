FROM rockylinux/rockylinux:10@sha256:d24beedc58f79b9e0e9289fedaa4fcbcbe692b1438883a86f177fd7c51053ca8 AS plain

# postfix holds the mta alternative that the package takes over and gives
# back on removal.
RUN dnf install -y cronie at strace util-linux postfix \
    && dnf clean all \
    && useradd -m alice \
    && useradd -m queuer

FROM plain AS systemd

RUN dnf install -y systemd \
    && dnf clean all

# Docker mounts the cgroup tree read-only unless the container is
# privileged; with CAP_SYS_ADMIN and without an AppArmor profile, whose
# docker-default denies mount, the container remounts its own cgroup
# namespace writable, which systemd needs as PID 1.
CMD ["sh", "-c", "mount -o remount,rw /sys/fs/cgroup && exec /usr/sbin/init"]
