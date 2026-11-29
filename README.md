# Projeto DevOps: dupla-09

## Informações do projeto

- Dupla: dupla-09
- Aluno A: Micael
- Aluno B: Rafael D Ribeiro
- Porta: 5009
- Mensagem: Ola da dupla 09

Site: https://micael-alencar.github.io/projeto-devops-dupla-09/

Status: https://micael-alencar.github.io/projeto-devops-dupla-09/status.html

Imagem: ghcr.io/micael-alencar/projeto-devops-dupla-09

## O fluxo completo

O código é enviado para o GitHub através do git push.
O GitHub Actions executa os testes automatizados.
Após a aprovação dos testes, o site e a página de status são publicados.
Ao enviar uma tag, a imagem Docker é construída e publicada no GHCR.
Por fim, baixamos a imagem, executamos o contêiner e testamos a API com curl.

## Linha do tempo

- v1: primeira versão publicada e funcionando na porta 5009.
- v2: a porta da aplicação foi alterada para 5010, causando um erro de conexão.
- v3: a alteração foi desfeita com git revert e a aplicação voltou a funcionar na porta 5009.

## O que os testes não pegaram

Os testes passaram porque utilizavam o cliente de teste do Flask, sem abrir uma porta de rede.

Mesmo com os testes aprovados, a versão v2 não respondeu ao curl porque a aplicação estava utilizando a porta 5010 e o Docker estava direcionando as conexões para a porta 5009.

Para evitar esse problema, poderíamos executar o contêiner durante o pipeline e realizar um teste com curl antes de publicar a imagem.

## Rollback

O rollback operacional foi realizado removendo o contêiner da v2 e executando novamente a v1, o serviço voltou a funcionar em 30,88 segundos.

O rollback no repositório foi realizado com git revert, desfazendo a alteração da porta sem apagar o histórico do Git. Depois foi publicada a versão v3.

## Quem fez o quê

### Aluno A - Micael

Fiquei responsável pela página de status, pela verificação da imagem publicada e pela execução das versões da API. Identifiquei a falha da v2 utilizando o curl e os logs do Docker, realizei o rollback operacional e depois corrigi o código utilizando git revert, publiquei a tag v3 e confirmei que a aplicação voltou a funcionar na porta 5009.

### Aluno B - Rafael

Fiquei responsável por configurar as branches e os pull requests, além de baixar e testar o projeto desde o início. Também criei e enviei o Dockerfile ao repositório, realizei a quebra proposital do código para testar o pipeline e configurei a publicação das imagens Docker, publicando a v1 e simulando uma falha na v2.