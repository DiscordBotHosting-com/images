FROM        --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/runtime-deps:9.0-noble
LABEL 	 	author="Izthar"

USER        container
ENV         USER=container HOME=/home/container
WORKDIR     /home/container

STOPSIGNAL SIGINT

COPY        ./../entrypoint.sh /entrypoint.sh
CMD         [ "/bin/bash", "/entrypoint.sh" ]
