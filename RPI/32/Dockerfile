FROM arm32v7/golang:trixie AS build

WORKDIR /usr/share/rusic/rusic

COPY go.mod go.sum ./
RUN go mod download

COPY main.go music.go ./
COPY rusic/rusic.go ./rusic/
RUN CGO_ENABLED=1 go build -o /usr/local/bin/rusic .

FROM arm32v7/debian:trixie

RUN apt-get update && \
    apt-get -y dist-upgrade && \
    apt-get -y install ffmpeg && \
    apt-get -y autoremove && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /usr/share/rusic/rusic

RUN mkdir -p rusic db thumbs Music nfo && \
    touch db/rusic.db log.txt && \
    chmod 755 log.txt

COPY --from=build /usr/local/bin/rusic ./main
COPY playing.jpg ./thumbs/playing.jpg

EXPOSE 8080

CMD ["./main"]