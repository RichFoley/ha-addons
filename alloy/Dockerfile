# Official Grafana image, pinned. When this changes, bump "version" in config.yaml
# so Home Assistant offers the update.
FROM grafana/alloy:v1.23.0

COPY config.alloy /etc/alloy/config.alloy

ENTRYPOINT ["/bin/alloy"]
CMD ["run", "/etc/alloy/config.alloy", "--storage.path=/data/alloy", "--server.http.listen-addr=0.0.0.0:12345"]
