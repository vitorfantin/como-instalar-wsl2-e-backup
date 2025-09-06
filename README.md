
# 🐧 WSL2 - Windows Subsystem for Linux 2

Este repositório é um guia prático sobre o **WSL2** (Windows Subsystem for Linux 2), incluindo instalação, configuração e como exportar/importar distribuições Linux para continuar seus trabalhos em qualquer máquina. 🚀

---

## ℹ️ O que é o WSL2?

O **WSL2** permite executar um kernel Linux completo diretamente no Windows, sem precisar de máquinas virtuais pesadas.  

**Benefícios principais:**
- ⚡ Performance muito melhor que o WSL1
- 🐧 Compatível com todos os softwares Linux
- 🔗 Integração nativa com Windows Explorer e Windows Terminal
- 💻 Ideal para desenvolvimento web, scripts e DevOps

---

## 🛠️ Como instalar o WSL2

### 1️⃣ Instalar o WSL usando o comando mais recente
Abra o **PowerShell como Administrador** e execute:

```powershell
wsl --install
```

> Esse comando:
> - Instala o WSL2
> - Configura o kernel Linux mais recente
> - Instala a distribuição padrão (Ubuntu) automaticamente

### 2️⃣ Verificar a versão do WSL
```powershell
wsl --version
```

Deve mostrar algo como:

```
WSL version: 1.3.13
Kernel version: 6.2.5
```

### 3️⃣ Listar distribuições instaladas
```powershell
wsl --list --verbose
```

Exemplo de saída:

```
  NAME      STATE           VERSION
* Ubuntu    Running         2
```

### 4️⃣ Instalar uma distribuição específica
```powershell
wsl --install -d Ubuntu-22.04
```

---

## 💾 Exportando uma distribuição Linux

Para criar um backup ou migrar sua distro:

```powershell
wsl --export <NomeDaDistribuicao> <Caminho\Para\Backup.tar>
```

Exemplo:

```powershell
wsl --export Ubuntu C:\Backups\UbuntuBackup.tar
```

📌 Dica: O arquivo `.tar` contém **todo o sistema e seus arquivos**.

---

## 📦 Importando uma distribuição em outra máquina

No novo computador, use:

```powershell
wsl --import <NovoNomeDaDistribuicao> <Caminho\DeInstalacao> <Caminho\DoBackup.tar> --version 2
```

Exemplo:

```powershell
wsl --import UbuntuNovo D:\WSL\Ubuntu C:\Backups\UbuntuBackup.tar --version 2
```

Depois, inicie sua distro com:

```powershell
wsl -d UbuntuNovo
```

---

## 🔧 Comandos úteis do WSL2

- ✅ Listar distribuições:  
```powershell
wsl --list --verbose
```

- ⭐ Definir distro padrão:  
```powershell
wsl --set-default <NomeDaDistribuicao>
```

- 🔄 Atualizar WSL e kernel:  
```powershell
wsl --update
```

- 🖥️ Abrir Linux no Windows Terminal:  
```powershell
wsl
```

---

## 📚 Referências

- [Documentação oficial do WSL](https://learn.microsoft.com/pt-br/windows/wsl/)
- [Guia de instalação do WSL](https://learn.microsoft.com/pt-br/windows/wsl/install)

---

⚡ Agora você está pronto para usar o **WSL2**, exportar e importar distribuições Linux e continuar seus projetos em qualquer máquina! 🐧💻
