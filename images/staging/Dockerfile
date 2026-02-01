FROM ubuntu:noble

LABEL maintainer="tsktp"

ARG SERVER_GAME_ARG="facepunch.walker garry.scenemap"
ARG SERVER_HOSTNAME_ARG="My Dedicated Server"
ARG SERVER_MOTD_ARG="Hello World!"

ENV SERVER_GAME_ARG=${SERVER_GAME_ARG}
ENV SERVER_HOSTNAME_ARG=${SERVER_HOSTNAME_ARG}
ENV SERVER_MOTD_ARG=${SERVER_MOTD_ARG}
ENV WINEPREFIX=/home/sboxserver/.wine64
ENV WINEARCH=win64
ENV DISPLAY=:0

RUN dpkg --add-architecture i386

RUN apt-get update -qq && \
	apt-get install -qq wine32:i386 wine64 xvfb lib32gcc-s1 curl wget winbind && \
	apt-get clean -qq all

RUN wget https://raw.githubusercontent.com/Winetricks/winetricks/master/src/winetricks && \
	chmod +x winetricks && \
	mv winetricks /usr/bin/
	
RUN adduser sboxserver

WORKDIR /home/sboxserver/
USER sboxserver

RUN mkdir -p /home/sboxserver/.wine64 && \
	mkdir /home/sboxserver/steamcmd && \
	mkdir /home/sboxserver/sbox
	
RUN DISPLAY=:0 xvfb-run -a -s "-screen 0 1024x768x24" winetricks -q dotnet10

RUN curl -sqL "https://steamcdn-a.akamaihd.net/client/installer/steamcmd_linux.tar.gz" | tar zxvf - -C /home/sboxserver/steamcmd

RUN /home/sboxserver/steamcmd/steamcmd.sh +@sSteamCmdForcePlatformType windows +force_install_dir /home/sboxserver/sbox +login anonymous +app_update 1892930 validate -beta staging +quit

RUN touch /home/sboxserver/start_server.sh
RUN chmod +x /home/sboxserver/start_server.sh

RUN echo '#!/bin/sh' > /home/sboxserver/start_server.sh && \
	echo '/home/sboxserver/steamcmd/steamcmd.sh +@sSteamCmdForcePlatformType windows +force_install_dir /home/sboxserver/sbox +login anonymous +app_update 1892930 validate -beta staging +quit' >> /home/sboxserver/start_server.sh && \
	echo 'wine /home/sboxserver/sbox/sbox-server.exe +game ${SERVER_GAME_ARG} +hostname "${SERVER_HOSTNAME_ARG}" +motd "${SERVER_MOTD_ARG}" "${SERVER_ADDITIONAL_ARGS}"' >> /home/sboxserver/start_server.sh

ENTRYPOINT ["/home/sboxserver/start_server.sh"]

EXPOSE 27015
EXPOSE 27016

VOLUME /home/sboxserver