# Informações Gerais

Existe um endpoint para criação de novos owners como alternativa ao Tradesquash Manager, o código foi portado parcialmente e disponibilizado através de uma API pública, acessível via chave privada. O token de acesso está armazenado no arquivo **Web.config** do projeto (essa chave pode ser alterada conforme necessário e a ideia principal é que apenas os administradores da aplicação tenham acesso).

## Endpoint

**Endpoint \[POST\]:** `~/api/owner/create`  
**Descrição:** Criar um novo owner utilizando as informações enviadas no corpo da requisição  
**Exemplo:** `http://localhost:51060/api/owner/create`:

<details>
<summary>Exemplo de requisição</summary>

```json
{
    "txtDomainPortal": "continental.tradesquash.com",
    "txtPortalName": "Catalogo Continental",
    "txtNmOwner": "Continental",
    "txtPhone": "(11) 2168-1171",
    "txtNmBusiness": "Electrolux do Brasil S/A",
    "txtCNPJ": "13492207000172",
    "txtAddress": "Rua Verbo Divino",
    "txtNrAddress": "1488",
    "txtCdZip": "04719-904",
    "txtState": "SP",
    "ddlCountry": 1,
    "ddlCompanySegment": 1,
    "txtDepartamentContact": "Marketing Brasil",
    "txtEmail": "suporte@tradesquash.com",
    "txtEmailContact": "andreza.santana@electrolux.com",
    "txtNameContact": "Andreza Santana",
    "txtPhoneContact": "(11) 2168-1171",
    "txtDefaultRegion": "Brasil",
    "txtDsRegion": "Brasil",
    "ddlLang": 1,
    "ddlPlan": 1,
    "txtUrlSite": "http://www.continentalbrasil.com.br",
    "ddlRequiredModeration": 1,
    "txtComplement": "",
    "token": "0000000000000000000000000000000000000000000000000000"
}
```
</details>

>>>
**(!)** Como o código da aplicação trabalha diretamente com o banco de dados e não existe transação aberta no processo de criação do owner, caso alguma rotina falhe durante a criação, os registros criados deverão ser excluídos manualmente no banco de dados. As principais tabelas afetadas são: **OWNER**, **CONTACT**, **USER**, **USER_ROLE**.
>>>

# Processo de criação

Atualmente a criação de um novo Owner é composta por três passos descritos abaixo:

**1. Criação de subdomínios na AWS (Route53)**

Cada cliente necessita de dois subdomínios, cujas entradas deverão ser criadas na Rota53 da AWS:
  - `{cliente}.tradesquash.com` para a vitrine, apontado para **vitrine.tradesquash.com**;
  - `admin-{cliente}.tradesquash.com` para o admin, apontando para **admin.tradesquash.com**.

**2. Liberação dos domínios criados na AWS (CloudFront)**

Adicionar os subdomínios criados como Alternate Domain Names (CNAMEs) no painel CloudFront

![image](/upload/aws_cloud_front.png)
![image2](/upload/aws_cloud_front_cnames.png) 

**3. Envio da requisição para o endpoint**

Enviar uma requisição com as informações do owner que será criado para o endpoint apresentado previamente - você pode utilizar ferramentas como [Postman](https://www.getpostman.com) ou [Insomnia](https://insomnia.rest), para tal.

> Os campos informados na requisição de exemplo são os campos mínimos necessários para criar um owner. Se houver a necessidade é possível alterar o código para cobrir outros cenários (embora não muito recomendável).
 