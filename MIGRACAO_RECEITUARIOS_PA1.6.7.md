# Migração de receituários — PA1.6.7

## Objetivo

Substituir o armazenamento de todos os receituários em `receituarios!A1` por um receituário por linha na aba `receituarios_v2`.

## Segurança da migração

- A aba antiga `receituarios` não é alterada nem excluída.
- `receituarios!A1` permanece como backup dos 49 registros existentes.
- A aba `receituarios_v2` é criada automaticamente na primeira leitura após a implantação do novo `Code.gs`.
- Cada linha contém ID, JSON do receituário, data de atualização e hash.
- A gravação nova ocorre antes da limpeza de linhas excedentes.

## Implantação

1. Faça uma cópia de segurança da planilha.
2. Substitua o conteúdo do projeto Apps Script pelo `Code.gs` da PA1.6.7.
3. Crie uma nova versão da implantação do App da Web.
4. Mantenha a mesma URL pública da implantação.
5. Entre novamente no Prescreve Agro para acionar a migração.

## Validação

1. Confirme a criação da aba `receituarios_v2`.
2. Confirme 50 linhas: um cabeçalho e 49 receituários.
3. Confirme que `receituarios!A1` continua com os 49 registros originais.
4. Abra alguns receituários antigos na plataforma.
5. Cadastre um novo receituário e confirme que ele aparece em uma nova linha.
6. Edite esse receituário e confirme que a linha correspondente foi atualizada.

## Observação

Não exclua a aba antiga até a validação completa e a criação de um backup externo.
