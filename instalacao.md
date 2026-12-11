# Tutorial instalação Kind em diversos Sistemas Operacionais

Este tutorial fornece instruções detalhadas sobre como instalar o **Kind (Kubernetes in Docker)** em diferentes sistemas operacionais: **Windows**, **Linux** e **macOS**. O Kind é uma ferramenta que facilita a criação de clusters Kubernetes locais utilizando o Docker (já instalado via Docker Desktop).

**Pré-requisitos:** Docker Desktop instalado e em execução, 4 GB a 8 GB de memória RAM livre recomendados e portas `80` e `443` desocupadas na máquina local.

---

## Windows

### 1. Instalação do Kind

#### Opção A — Via `winget` (recomendado no Windows 10/11)

- Abra o PowerShell **como administrador** e execute:

```powershell
winget install Kubernetes.kind
```

- Feche e abra novamente o PowerShell após a conclusão.

#### Opção B — Instalação manual via PowerShell

- Abra o PowerShell **como administrador** e execute os seguintes comandos:

```powershell
# Baixe o executável do Kind
curl.exe -Lo kind-windows-amd64.exe https://kind.sigs.k8s.io/dl/v0.33.0/kind-windows-amd64

# Mova o executável para o diretório de sistema
Move-Item -Path .\kind-windows-amd64.exe -Destination C:\Windows\System32\kind.exe
```

### 2. Verificação da Instalação

- Execute os seguintes comandos para verificar se o Kind e o `kubectl` estão disponíveis:

```powershell
kind --version
kubectl version --client
```

---

## Linux

### 1. Instalação do Kind

- Execute os seguintes comandos no terminal:

```bash
# Baixe o executável do Kind (arquitetura x86_64 / amd64)
sudo curl -Lo /usr/local/bin/kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64

# (Caso utilize arquitetura ARM64 / aarch64, substitua kind-linux-amd64 por kind-linux-arm64 na URL acima)

# Dê permissões de execução ao Kind
sudo chmod +x /usr/local/bin/kind
```

### 2. Verificação da Instalação

- Execute os seguintes comandos para verificar se o Kind e o `kubectl` estão disponíveis:

```bash
kind --version
kubectl version --client
```

---

## macOS

### 1. Instalação do Homebrew (se ainda não tiver)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. Instalação do Kind

```bash
brew install kind
```

### 3. Verificação da Instalação

- Execute os seguintes comandos para verificar se o Kind e o `kubectl` estão disponíveis:

```bash
kind --version
kubectl version --client
```

---

## Nota sobre o `kubectl`

O Docker Desktop normalmente já instala o `kubectl` automaticamente. Caso o comando `kubectl version --client` retorne erro informando que o comando não foi encontrado, instale o `kubectl` conforme o seu sistema operacional:

### Windows (PowerShell como administrador)

```powershell
winget install -e --id Kubernetes.kubectl
```

Ou manualmente:

```powershell
curl.exe -LO https://dl.k8s.io/release/v1.37.0/bin/windows/amd64/kubectl.exe
Move-Item -Path .\kubectl.exe -Destination C:\Windows\System32\kubectl.exe
```

### Linux

_(Para arquitetura ARM64, troque `/amd64/` por `/arm64/` na URL abaixo)_

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl
```

### macOS

```bash
brew install kubectl
```

---

Após seguir essas etapas, o Kind estará instalado e pronto para uso em seu sistema operacional (com o Docker Desktop aberto e em execução). Agora, você pode usar o Kind para criar clusters Kubernetes locais para desenvolvimento e testes. Consulte a documentação oficial do Kind para mais detalhes sobre como usar a ferramenta: [Kind Documentation](https://kind.sigs.k8s.io/).


## Caso apresente algum problema

### Configuração da variável de ambiente PATH do kind (Windows)

**1. Verificar o PATH do usuário**

```powershell
# Exibe o conteúdo atual da variável de ambiente PATH do usuário
[Environment]::GetEnvironmentVariable("Path", "User")
```

**2. Adicionar a pasta bin ao PATH da sessão atual**

```powershell
# Adiciona a pasta C:\Users\AMD\bin ao PATH do PowerShell atual
$env:Path += ";$HOME\bin"
```

> Observação: essa alteração vale apenas para a sessão atual do PowerShell. Para torná-la permanente, é necessário configurar a variável de ambiente do usuário.

**3. Verificar se o Windows reconhece o executável**

```powershell
# Localiza o executável kind.exe nos diretórios configurados no PATH
where.exe kind
```

Resultado esperado:

```text
C:\Users\AMD\bin\kind.exe
```

**4. Verificar a versão do kind**

```powershell
# Exibe a versão instalada do kind
kind version
```

Resultado esperado:

```text
kind v0.20.0 go1.20.4 windows/amd64
```

**Conclusão:** o kind foi instalado corretamente e está funcionando. A configuração do PATH permite executar o comando `kind` de qualquer diretório do terminal, sem precisar informar o caminho completo do executável.