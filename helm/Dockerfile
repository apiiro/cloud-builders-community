# Pinned, not :slim, so each rebuild is a reviewed base move. 594.0.1-slim is Debian 13 with no compiler
# toolchain, so the libtiff that libc-devtools pulled into the 3.17.0 build is gone.
FROM gcr.io/google.com/cloudsdktool/cloud-sdk:594.0.1-slim

ARG HELM_VERSION=v3.22.1
ENV HELM_VERSION=$HELM_VERSION

COPY kubectl.bash /builder/kubectl.bash
COPY helm.bash /builder/helm.bash

RUN chmod +x /builder/helm.bash /builder/kubectl.bash && \
  mkdir -p /builder/helm && \
  apt-get update && \
  apt-get upgrade -y && \
  apt-get install -y --no-install-recommends curl kubectl google-cloud-cli-gke-gcloud-auth-plugin python3 python3-pip && \
  curl -SL https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz -o helm.tar.gz && \
  tar zxvf helm.tar.gz --strip-components=1 -C /builder/helm linux-amd64 && \
  rm helm.tar.gz && \
  apt-get --purge -y autoremove && \
  apt-get clean && \
  rm -rf /var/lib/apt/lists/*

ENV PATH=/builder/helm/:$PATH
ENV USE_GKE_GCLOUD_AUTH_PLUGIN=True

ENTRYPOINT ["/builder/helm.bash"]
