# Hello World - Go 🐹

Un simple programa "Hola Mundo" escrito en Go.

## Requisitos

- Go 1.21 o superior

## Instalación de Go

### 🍎 macOS

**Usando Homebrew:**
```bash
brew install go
```

**Instalación manual:**
1. Descarga el instalador desde [go.dev/dl](https://go.dev/dl/)
2. Abre el archivo `.pkg` descargado
3. Sigue las instrucciones del instalador
4. Verifica la instalación:
```bash
go version
```

### 🐧 Linux

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install golang-go
```

**Fedora:**
```bash
sudo dnf install golang
```

**Instalación manual (cualquier distro):**
```bash
# Descargar Go (ajusta la versión según necesites)
wget https://go.dev/dl/go1.21.0.linux-amd64.tar.gz

# Extraer a /usr/local
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.21.0.linux-amd64.tar.gz

# Agregar al PATH (añadir a ~/.bashrc o ~/.zshrc)
export PATH=$PATH:/usr/local/go/bin

# Verificar instalación
go version
```

### 🪟 Windows

**Usando Chocolatey:**
```powershell
choco install golang
```

**Usando Winget:**
```powershell
winget install GoLang.Go
```

**Instalación manual:**
1. Descarga el instalador `.msi` desde [go.dev/dl](https://go.dev/dl/)
2. Ejecuta el instalador y sigue las instrucciones
3. Abre una nueva terminal y verifica:
```powershell
go version
```

## Ejecución

```bash
# Clonar el repositorio
git clone https://github.com/luiscarlosge/hello-world-go.git
cd hello-world-go

# Ejecutar directamente
go run main.go

# O compilar y ejecutar
go build -o hola
./hola        # Linux/macOS
.\hola.exe    # Windows
```

## Salida esperada

```
¡Hola, Mundo! 🌎
```

## Licencia

MIT
