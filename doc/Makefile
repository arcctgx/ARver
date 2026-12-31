USER = $(shell id -u)
GROUP = $(shell id -g)

arver_usage.gif: arver_usage.cast
	docker run --rm -u "${USER}:${GROUP}" -v ${PWD}:/data asciicast2gif:v0.2.1 $< $@
