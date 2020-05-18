The Grafana plugin enables integration of the Historical Datastore as a datasource in [Grafana](http://grafana.org/).

For more information visit: [https://grafana.com/plugins/linksmart-hds-datasource](https://grafana.com/plugins/linksmart-hds-datasource)

# Plugin Installation

## Install on Grafana Service

Assuming that Grafana is  [installed](http://docs.grafana.org/installation/)  as a service:
```bash
grafana-cli plugins install linksmart-hds-datasource
```

## Install on Dockerized Grafana

The following commands runs the latest Grafana with the latest published HDS plugin:

```bash
docker run -p 3000:3000 -e "GF_INSTALL_PLUGINS=linksmart-hds-datasource" --name=grafana grafana/grafana
```

## Install from source

Click here to expand...

### Install on Grafana Service

Assuming that Grafana is [installed](http://docs.grafana.org/installation/) as a service, clone the repository into Grafana's [plugin directory](http://docs.grafana.org/plugins/installation/#grafana-plugin-directory) and restart Grafana.

```bash
git clone https://code.linksmart.eu/scm/hds/grafana-hds-datasource.git linksmart-hds
```

### Install on Dockerized Grafana

-   Make a directory for Grafana, e.g.:

```bash
mkdir  /home/user/grafana
```

-   Enter the above directory and clone the plugin into Grafana's [plugins directory](http://docs.grafana.org/plugins/installation/#grafana-plugin-directory)
```bash
cd  /home/user/grafana
git clone https://code.linksmart.eu/scm/hds/grafana-hds-datasource.git plugins/linksmart-hds
```

-   Get the Grafana image and run it (change the path for directory on host):

```bash
docker run -p 3000:3000 --name=grafana -v /home/user/grafana:/var/lib/grafana grafana/grafana
```

# Configuration

See in [README](https://github.com/linksmart/grafana-hds-datasource/blob/master/README.md#configuration) of the code repository