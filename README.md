# Agenda Pastoral — distribuição pública

Este repositório público contém apenas o necessário para o aplicativo
**Agenda Pastoral** se atualizar sozinho:

- `version.json` — manifesto da versão mais nova (número da versão, endereço
  do APK e notas em linguagem simples). O app lê este arquivo para saber se
  há atualização.
- `agenda-pastoral.apk` — o aplicativo Android mais recente, assinado com a
  chave fixa do projeto (instala por cima da versão anterior, mantendo os
  dados).

Não há código-fonte aqui. Os arquivos são publicados automaticamente pelo
GitHub Actions do repositório principal a cada nova versão — não edite
manualmente.
