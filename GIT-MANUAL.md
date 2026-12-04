# Manual de consulta --- Git e GitHub

**Ambiente:** Windows + Apache NetBeans + Java\
**Objetivo:** Salvar versões do projeto localmente e sincronizá-las com
o GitHub.

------------------------------------------------------------------------

## 1. Fluxo padrão de trabalho

Sempre que fizer alterações no projeto e quiser salvá-las:

``` bash
git status
git add .
git commit -m "Descrição da alteração"
git push
```

### O que cada comando faz?

  Comando                 Função
  ----------------------- -------------------------------------
  `git status`            Mostra os arquivos modificados
  `git add .`             Prepara todas as alterações
  `git commit -m "..."`   Salva uma versão no histórico local
  `git push`              Envia os commits ao GitHub

**Exemplo prático:**

``` bash
git status
git add .
git commit -m "Adiciona tela de login"
git push
```

## 2. Exemplos de mensagens para commits

Procure escrever mensagens curtas que expliquem o que foi alterado.

``` bash
git commit -m "Adiciona tela de cadastro"
git commit -m "Corrige erro no botão de login"
git commit -m "Implementa conexão com banco de dados"
git commit -m "Adiciona validação de campos"
git commit -m "Atualiza interface principal"
git commit -m "Remove código não utilizado"
```

## 3. Outros comandos importantes

  -----------------------------------------------------------------------
  Comando                             Para que serve
  ----------------------------------- -----------------------------------
  `git log --oneline`                 Mostra o histórico resumido

  `git diff`                          Mostra alterações ainda não
                                      adicionadas

  `git diff --staged`                 Mostra alterações preparadas para
                                      commit

  `git branch`                        Lista as branches

  `git branch -M main`                Renomeia a branch atual para main

  `git remote -v`                     Mostra os repositórios remotos

  `git pull`                          Baixa e integra atualizações do
                                      remoto

  `git restore arquivo.java`          Descarta alterações não adicionadas
                                      de um arquivo

  `git show`                          Mostra detalhes do último commit
  -----------------------------------------------------------------------

## 4. Quando começar a trabalhar em outro computador

Antes de começar a editar um projeto que já está no GitHub:

``` bash
git pull
```

Isso atualiza sua cópia local com as alterações remotas.

Depois de terminar suas alterações:

``` bash
git add .
git commit -m "Descrição da alteração"
git push
```

## 5. Modelo completo de exemplo

Imagine que você esteja desenvolvendo um sistema de cadastro de alunos
no NetBeans.

Você: 1. Abriu o projeto. 2. Criou uma nova classe chamada `Aluno.java`.
3. Implementou os atributos e métodos. 4. Quer salvar essa alteração no
GitHub.

**Passo 1 --- Conferir alterações**

``` bash
git status
```

**Passo 2 --- Preparar arquivos**

``` bash
git add .
```

**Passo 3 --- Criar uma versão**

``` bash
git commit -m "Cria classe Aluno"
```

**Passo 4 --- Enviar ao GitHub**

``` bash
git push
```

Pronto! Sua nova versão estará registrada localmente e enviada ao
GitHub.

## 6. Problemas comuns

  ---------------------------------------------------------------------------
  Problema                                Possível solução
  --------------------------------------- -----------------------------------
  `nothing to commit`                     Não existem alterações novas para
                                          salvar

  `not a git repository`                  Você não está na pasta correta

  `rejected` ao executar push             Pode haver alterações remotas que
                                          precisam ser baixadas com
                                          `git pull`

  `fatal: remote origin already exists`   O remoto já foi configurado;
                                          confira com `git remote -v`

  Erro de autenticação                    Verifique sua autenticação no
                                          GitHub
  ---------------------------------------------------------------------------

**Atenção:** antes de executar comandos para corrigir erros, confira a
mensagem completa. Não use `git reset --hard` ou `git push --force` sem
entender as consequências.

## 7. Resumo para consulta rápida

``` bash
# CONFERIR ALTERAÇÕES
git status

# PREPARAR ALTERAÇÕES
git add .

# SALVAR VERSÃO LOCAL
git commit -m "Descrição da alteração"

# ENVIAR AO GITHUB
git push

# BAIXAR ATUALIZAÇÕES
git pull

# VER HISTÓRICO
git log --oneline
```

## 8. Regra de ouro

-   **Add:** prepara os arquivos.
-   **Commit:** registra uma versão no computador.
-   **Push:** envia as versões para o GitHub.
-   **Pull:** traz atualizações do GitHub para o computador.

Lembre-se: `commit` não envia nada para a internet. Para sincronizar com
o GitHub, você precisa executar `push`.

**Este é seu fluxo padrão de trabalho com Git!**
