FROM ubuntu:22.04
ENV ZK_USER=zookeeper \
ZK_DATA_DIR=/var/lib/zookeeper/data \
ZK_DATA_LOG_DIR=/var/lib/zookeeper/log \
ZK_LOG_DIR=/var/log/zookeeper \
JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

ARG ZK_DIST=zookeeper-3.8.8
ARG APACHE_ZK_DIST=apache-zookeeper-3.8.8-bin

RUN set -eux; \
    apt-get update; \
    apt-get install -y ca-certificates gnupg openjdk-8-jre-headless wget netcat-openbsd; \
    tmp_dir="$(mktemp -d)"; \
    trap 'rm -rf "$tmp_dir"' EXIT; \
    export GNUPGHOME="$tmp_dir/gnupg"; \
    mkdir -m 700 "$GNUPGHOME"; \
    archive=https://archive.apache.org/dist/zookeeper; \
    tarball="${APACHE_ZK_DIST}.tar.gz"; \
    release_url="$archive/$ZK_DIST/$tarball"; \
    signer=3F7A1D16FA4217B1DC75E1C9FFE35B7F15DFA1BA; \
    pinned_keys="$tmp_dir/release-signing.gpg"; \
    wget -nv -O "$tmp_dir/KEYS" "$archive/KEYS"; \
    wget -nv -O "$tmp_dir/$tarball" "$release_url"; \
    wget -nv -O "$tmp_dir/$tarball.asc" "$release_url.asc"; \
    gpg --batch --import "$tmp_dir/KEYS"; \
    gpg --batch --export "$signer" > "$pinned_keys"; \
    test -s "$pinned_keys"; \
    gpg --batch --no-default-keyring --keyring "$pinned_keys" \
        --verify "$tmp_dir/$tarball.asc" "$tmp_dir/$tarball"; \
    tar -xzf "$tmp_dir/$tarball" -C /opt; \
    ln -sT "/opt/$APACHE_ZK_DIST" /opt/zookeeper; \
    (cd /opt/zookeeper && rm -rf \
        CHANGES.txt README.txt NOTICE.txt README_packaging.txt build.xml \
        config contrib dist-maven docs ivy.xml ivysettings.xml recipes src \
        "$APACHE_ZK_DIST.jar.asc" "$APACHE_ZK_DIST.jar.md5" "$APACHE_ZK_DIST.jar.sha1"); \
    apt-get autoremove -y wget; \
    rm -rf /var/lib/apt/lists/*

#Copy configuration generator script to bin
COPY scripts /opt/zookeeper/bin/

# Create a user for the zookeeper process and configure file system ownership 
# for nessecary directories and symlink the distribution as a user executable
RUN set -x \
	&& useradd $ZK_USER \
    && [ `id -u $ZK_USER` -eq 1000 ] \
    && [ `id -g $ZK_USER` -eq 1000 ] \
    && mkdir -p $ZK_DATA_DIR $ZK_DATA_LOG_DIR $ZK_LOG_DIR /usr/share/zookeeper /tmp/zookeeper /usr/etc/ \
	&& chown -R "$ZK_USER:$ZK_USER" /opt/$APACHE_ZK_DIST $ZK_DATA_DIR $ZK_LOG_DIR $ZK_DATA_LOG_DIR /tmp/zookeeper \
	&& ln -s /opt/zookeeper/conf/ /usr/etc/zookeeper \
	&& ln -s /opt/zookeeper/bin/* /usr/bin \
	&& ln -s /opt/zookeeper/lib/* /usr/share/zookeeper 
