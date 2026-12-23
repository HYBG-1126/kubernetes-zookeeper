VERSION=1.0-3.8.8
PROJECT_ID=hybg
PROJECT=docker.io/${PROJECT_ID}

all: build

build:
	docker build --pull -t ${PROJECT}/kubernetes-zookeeper:${VERSION} .

push: build
	gcloud docker --push ${PROJECT}/kubernetes-zookeeper:${VERSION}

.PHONY: all build push
