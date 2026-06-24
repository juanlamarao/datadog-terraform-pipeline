Para preparar no runner:

sudo mkdir -p /opt/datadog-iac-poc
sudo chown -R "$USER:$USER" /opt/datadog-iac-poc

chmod +x scripts/*.sh scripts/*.py
DATADOG_IAC_POC_HOME=/opt/datadog-iac-poc ./scripts/bootstrap_poc_storage.sh

Para ver as orgs descobertas automaticamente:

DATADOG_IAC_POC_HOME=/opt/datadog-iac-poc ./scripts/discover-orgs.sh

Para rodar uma org:

DATADOG_IAC_POC_HOME=/opt/datadog-iac-poc ./scripts/run-terraform.sh plan org-a

Para adicionar uma nova organização, agora você só edita:

/opt/datadog-iac-poc/catalog/orgs.json

Depois roda novamente:

DATADOG_IAC_POC_HOME=/opt/datadog-iac-poc ./scripts/bootstrap_poc_storage.sh
