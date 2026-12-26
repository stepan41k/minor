COMPOSE ?= sudo docker compose

SERVICES := $(shell find .. -mindepth 2 -name "go.mod" -exec dirname {} \;)

.PHONY: up build rebuild recreate down clean logs log all update $(SERVICES)

up:
	$(COMPOSE) up -d

build:
	$(COMPOSE) build

rebuild:
	$(COMPOSE) up -d --build

recreate:
	$(COMPOSE) up -d --build --renew-anon-volumes

build-%:
	$(COMPOSE) build $*

up-%:
	$(COMPOSE) up -d --build $*

down:
	$(COMPOSE) down

clean:
	$(COMPOSE) down -v

logs:
	$(COMPOSE) logs -f

# make log service=auth-service
log:
	$(COMPOSE) logs -f $(service)

all: update

update: $(SERVICES)

$(SERVICES):
	@echo "---------------------------------------------------"
	@cd $@ && go get -u ./...
	@echo "Done for $@"
