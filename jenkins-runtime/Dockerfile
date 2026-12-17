FROM docker:cli AS dockercli

FROM jenkins/jenkins:2.580.3-jdk21

COPY --from=dockercli /usr/local/bin/docker /usr/local/bin/docker

COPY --from=dockercli /usr/local/libexec/docker/cli-plugins/ /usr/local/libexec/docker/cli-plugins/