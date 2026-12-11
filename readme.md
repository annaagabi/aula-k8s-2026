# Aula Prática — Orquestração de Containers com Kubernetes (Kind)

> **Pré-requisitos:**
>
> - Docker em execução (Docker Desktop no Windows/macOS ou Docker Engine no Linux)
> - `kind` e `kubectl` instalados (consulte o Material Complementar)
> - Recomendado: pelo menos **4 GB a 8 GB de RAM livre** e portas **80** e **443** desocupadas na máquina local.
> - **Nota sobre Docker Hub:** os comandos `docker build` e `docker run` servem para testar a imagem localmente. O comando `docker push` para `helderprado/...` exige permissão na conta do autor; nos manifestos `.yaml`, utilizaremos diretamente as imagens públicas já publicadas no Docker Hub (ou, se preferir usar a sua própria imagem, altere o nome para o seu usuário do Docker Hub ou carregue a imagem no Kind com `kind load docker-image <IMAGEM> --name k8s-cluster`).

---

## Instalando o Kubernetes através do Kind e criando um cluster

Digitar no terminal (a partir da pasta raiz `aula-k8s`):

```bash
# Verificação da instalação do Kind
kind --version

# Verificação da instalação do kubectl
kubectl version --client

# Criando nosso cluster Kubernetes utilizando o Kind
kind create cluster

# Para se conectar ao cluster nas configurações do Kubernetes para o contexto do Kind
kubectl cluster-info --context kind-kind

# Verificando os nós disponíveis utilizando o kubectl
kubectl get nodes

# Verificando que o cluster está rodando no Docker
docker ps -a

# Excluindo o cluster simples antes de criar o cluster com múltiplos nós
kind delete cluster
```

---

## Criando Cluster com múltiplos nós utilizando o Kind

Digitar no terminal:

```bash
# Entrando no diretório da criação do cluster
cd 1.criar-cluster

# Criar o cluster com 3 nós workers e 1 control-plane no cluster
kind create cluster --config=cluster.yaml --name=k8s-cluster

# Aplicar o novo contexto para se conectar ao arquivo de configuração do kubectl
kubectl cluster-info --context kind-k8s-cluster

# Verificando os nós disponíveis
kubectl get nodes

# Verificando cada container do cluster
docker ps -a
```

---

## Criando o primeiro Pod no cluster Kubernetes com a nossa aplicação

Digitar no terminal:

```bash
# Acessar o diretório
cd ../2.criar-pod

# [Opcional] Criar e testar a imagem Docker da aplicação localmente
cd aplicacao
docker build -t helderprado/servidor-python:1.0 .
docker run --rm -p 8000:8000 -e USERNAME=kubernetes -e PASSWORD=sou-um-segredo helderprado/servidor-python:1.0
# Pressione Ctrl+C no terminal dos logs para derrubar e remover o container
cd ..

# Criar o Secret com as variáveis de ambiente exigidas pela aplicação
kubectl apply -f secret.yaml

# Criar o Pod utilizando o arquivo de configuração .yaml
kubectl apply -f pod.yaml

# Verificando a situação atual do Pod criado
kubectl get pods

# Verificando as informações do Pod utilizando o comando kubectl describe
kubectl describe pod servidor-python

# Verificando os logs do Pod utilizando o comando kubectl logs
kubectl logs servidor-python

# Fazendo um port-forward para acessar a porta 8000 do container no Pod
kubectl port-forward pod/servidor-python 8000:8000
# Acesse http://localhost:8000 e http://localhost:8000/variaveis_de_ambiente

# Pressione Ctrl+C para sair do redirecionamento de portas

# Excluindo o Pod criado (mantenha o Secret para as próximas etapas)
kubectl delete pod servidor-python
```

---

## Criando o primeiro ReplicaSet da nossa aplicação

Digitar no terminal:

```bash
# Acessando a pasta 3.criar-replicaset
cd ../3.criar-replicaset

# Criando o ReplicaSet com 5 réplicas da aplicação
kubectl apply -f replicaset.yaml

# Verificando o ReplicaSet criado
kubectl get replicaset

# Verificando os Pods ativos com o ReplicaSet
kubectl get pods

# Deletando um Pod aleatório (substitua <NOME_DO_POD> pelo nome de um dos Pods listados)
kubectl delete pod <NOME_DO_POD>

# Verificando novamente os Pods ativos e o ReplicaSet
kubectl get pods
kubectl get replicaset

# [Opcional] Atualizando e testando localmente a imagem da aplicação para a versão 2.0
cd aplicacao-atualizada
docker build -t helderprado/servidor-python:2.0 .
docker run --rm -p 8000:8000 helderprado/servidor-python:2.0
# Pressione Ctrl+C no terminal dos logs para derrubar e remover o container
cd ..
```

Altere a tag da imagem no arquivo `3.criar-replicaset/replicaset.yaml` de `1.0` para `2.0` (`helderprado/servidor-python:2.0`), salve e continue:

```bash
# Atualizando as configurações do ReplicaSet
kubectl apply -f replicaset.yaml

# Verificando os Pods ativos
kubectl get pods

# Verificando as informações de um dos Pods antigos (ainda estará na versão 1.0)
kubectl describe pod <NOME_DO_POD>

# Deletando um Pod aleatório do ReplicaSet
kubectl delete pod <NOME_DO_POD>

# Verificando os Pods ativos
kubectl get pods

# Verificando as informações do Pod mais novo (já estará na versão 2.0)
kubectl describe pod <NOME_DO_POD_MAIS_NOVO>

# Deletando o ReplicaSet do servidor-python
kubectl delete replicaset servidor-python

# Verificando os Pods ativos
kubectl get pods
```

---

## Criando o primeiro Deployment da nossa aplicação

Digitar no terminal:

```bash
# Acessando a pasta 4.criar-deployment
cd ../4.criar-deployment

# Garantindo que o Secret exista no cluster
kubectl apply -f ../2.criar-pod/secret.yaml

# Criando o Deployment com 5 réplicas da aplicação (versão 1.0)
kubectl apply -f deployment.yaml

# Verificando a situação dos Pods, Deployments e ReplicaSets
kubectl get pods
kubectl get deployments
kubectl get replicasets
```

Altere a versão da imagem no arquivo `4.criar-deployment/deployment.yaml` de `1.0` para `2.0` (`helderprado/servidor-python:2.0`), salve e continue:

```bash
# Atualizando as configurações do Deployment
kubectl apply -f deployment.yaml

# Verificando a atualização gradual dos Pods
kubectl get pods

# Verificando as informações de um dos Pods
kubectl describe pod <NOME_DO_POD>

# Verificando a situação dos ReplicaSets
kubectl get replicasets
```

---

## Criando o primeiro Service da nossa aplicação

Digitar no terminal:

```bash
# Acessando a pasta 5.criar-service
cd ../5.criar-service

# Criando o Service do tipo ClusterIP utilizando o arquivo manifesto
kubectl apply -f service-cluster-ip.yaml

# Verificando os Services ativos
kubectl get services
kubectl get svc

# Fazendo um port-forward para acessar a porta do Service
kubectl port-forward svc/servidor-python-service 8000:80

# Pressione Ctrl+C para sair do redirecionamento de portas

# Deletando o Service do tipo ClusterIP do servidor-python
kubectl delete svc servidor-python-service

# Criando o Service do tipo NodePort utilizando o arquivo manifesto
kubectl apply -f service-node-port.yaml

# Verificando novamente os Services ativos
kubectl get svc

# Fazendo um port-forward para acessar a porta do Service NodePort
kubectl port-forward svc/servidor-python-service 30001:80

# Pressione Ctrl+C para sair do redirecionamento de portas

# Deletando o Service do tipo NodePort do servidor-python
kubectl delete svc servidor-python-service

# Criando o Service do tipo LoadBalancer utilizando o arquivo manifesto
# Obs.: no Kind (sem MetalLB/cloud-provider), o EXTERNAL-IP permanece <pending>
kubectl apply -f service-load-balancer.yaml
kubectl get svc
```

---

## Criando o primeiro Ingress da nossa aplicação

Digitar no terminal:

```bash
# Acessando a pasta 6.criar-ingress
cd ../6.criar-ingress

# Instalando o Ingress Controller (NGINX) configurado para o Kind
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Aguardando o Ingress Controller ficar pronto
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# Criando o recurso Ingress utilizando o arquivo manifesto
kubectl apply -f ingress.yaml

# Verificando o Ingress criado
kubectl get ingress
```

Acesse via navegador a URL `http://localhost` ou verifique a mudança de Pod via terminal:

- **Linux / macOS / Git Bash / WSL:**

```bash
for i in {1..10}; do curl http://localhost -w "\n"; done
```

- **Windows (PowerShell):**

```powershell
1..10 | ForEach-Object { (Invoke-RestMethod http://localhost).message }
```

---

## AutoScaling, comunicação entre Pods e Teste de Carga

Digitar no terminal:

```bash
# Acessando a pasta 7.criar-hpa
cd ../7.criar-hpa

# Acessar a pasta metric-server
cd metric-server

# Fazer a instalação do Metrics Server via arquivo manifesto
kubectl apply -f components.yaml

# Voltando para a pasta 7.criar-hpa
cd ..

# Aguarde o pod do metrics-server ficar Running/Ready (1/1)
kubectl get pods -n kube-system

# Aplicando a configuração do HPA
kubectl apply -f hpa.yaml

# Subir o Deployment e o Service do teste de carga
kubectl apply -f teste-de-carga.yaml

# Verificar se todos os recursos estão rodando
kubectl get all
```

Em um **segundo terminal**, acompanhe o HPA em tempo real:

```bash
kubectl get hpa -w
```

No **primeiro terminal**, adicione um `port-forward` para acessar a interface do teste de carga:

```bash
kubectl port-forward svc/teste-carga-svc 8089:80
```

Acesse a aplicação do teste de carga via navegador em `http://localhost:8089` e preencha:

- **Number of users:** `50` (ou `100`)
- **Spawn rate:** `10`
- **Host:** `http://servidor-python-service`

---

## Exclusão dos recursos

Digitar no terminal:

```bash
# Deletar todos os recursos que foram criados no namespace default
kubectl delete all --all
kubectl delete secret servidor-python-secrets
kubectl delete ingress servidor-python-ingress
kubectl delete hpa servidor-python

# Ou excluir o cluster completo criado no Kind
kind delete cluster --name k8s-cluster
```
