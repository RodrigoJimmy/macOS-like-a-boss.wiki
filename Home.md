# MacOS Like a Boos

Antes de tudo, atualize o seu MacOS. Abra a _App Store_ e verifique se há atualizações disponíveis.
Só continue depois de ter baixado e instalado toas as atualizações.

## Gerenciador de programas/pacotes

Vamos utilizar o [homebrew](https://brew.sh/) como nossa ferramenta para instalar e atualizar programas no Mac, inclusive programas que possuem interface gráfica como Skype, Slack, GitHub Desktop, Atom, etc.

### Instalando o Homebrew

Instalar o homebrew, ou brew para os íntimos, é bem simples. Basta executar o seguinte comando no seu terminal:

```bash
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Ao executar esse script no seu macOS, será exibido um resumo das alterações que ele pretende fazer e ao final será requisitada sua senha, já que o brew precisa criar alguns diretórios onde é necessário privilégios de administrador.

Na maioria dos casos o brew irá baixar e instalar os pacotes sem a necessidade da senha de administrador. Porém, alguns programas como o java jre/sdk, precisam da senha.

**Nota**: O jeito mais rápido de abrir o terminal é usar a combinação `CMD` + `Space`: terminal
**Nota2**: Pode ser que demore um pouco, pois o brew precisa do _Command Line Tools_ do Xcode.

### Homebrew Cask

Com o brew instalado, podemos adicionar o "repositório" Cask, onde estão disponível programas com interface gráfica.
Eu prefiro utilizar o Cask para não ter que ficar acessando o site do projeto, baixando, instalando e me preocupando com as atualizações. Utilizando o Cask, basta instalar uma única vez e utilizar `brew update` para atualizar todos os pacotes.

Instalar o Cask é bem simples:

```bash
brew tap caskroom/cask
```

## Instalando programas

Com o `brew` instalado, fica fácil de instalar qualquer aplicativo que precisarmos. Abaixo eu dividi por categorias. Não instale tudo cegamente, comece instalando somente o que é necessário, somente o que você vai usar e quando sentir falta de alguma coisa, aí sim instale o que estiver precisando.

### Utilitários para SysAdmins

### Utilitários para Desenvolvedoers

### Multimídia / Players / Codecs

### Social

