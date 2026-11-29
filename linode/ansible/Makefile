SHELL:=/usr/bin/env bash

VENV:=uv run --

PHONY:=help
help:
	@echo "Try make play args=\"-i myinventory --limit myhost play-myplay.yml\" to run Ansible"

play: setup
	$(VENV) ansible-playbook $(args)

# Pass in github.actor and github.token for example
play-ci: setup
	PODMAN_USER=$(PODMAN_USER) PODMAN_PASSWORD=$(PODMAN_PASSWORD) $(VENV) ansible-playbook $(args)

play-%: setup
	$(VENV) ansible-playbook -i inventory/personal.yml play-$*.yml $(args)

vps.puttehi.eu:
	$(VENV) ansible-playbook -i inventory/personal.yml --limit vps.puttehi.eu $(args)

setup: venv
	$(VENV) ansible-galaxy install -r requirements.yml

venv:
	uv sync
