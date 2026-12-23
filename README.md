# Simulador salarial do PJU

Simulador da remuneração na ativa e do provento de aposentadoria dos servidores do Poder Judiciário da União, com cargo efetivo ou somente em comissão, com tabelas de 2026 a 2028.

> **Este simulador não substitui os cálculos oficiais do órgão pagador.** Os resultados são estimativas. A página não é oficial nem tem vínculo com órgão público.

**Autor:** Marcelo Barros Marques
**E-mail:** marcelobarrosmarques@gmail.com
**Substack:** https://substack.com/@marcelomarques221979

## Como hospedar no GitHub Pages

O site é um único arquivo, `index.html`. Não é preciso instalar nada.

### 1. Criar o repositório

1. Entre em https://github.com com a sua conta.
2. Clique em **+** e em **New repository**.
3. Em **Repository name**, digite `simulador-pju`.
4. Marque **Public**. No plano gratuito, o GitHub Pages exige repositório público.
5. Clique em **Create repository**.

### 2. Enviar os arquivos

1. Na página do repositório vazio, clique em **uploading an existing file**. Se o repositório já tiver arquivos, use **Add file** e **Upload files**.
2. Arraste `index.html` e `README.md`. O nome `index.html` deve ficar exatamente assim, em minúsculas.
3. Clique em **Commit changes**.

### 3. Ativar o site

1. No repositório, abra **Settings** e, na barra lateral, **Pages**.
2. Em **Build and deployment**, no campo **Source**, escolha **Deploy from a branch**.
3. Em **Branch**, escolha `main` e a pasta **/(root)**.
4. Clique em **Save**.

Aguarde alguns minutos e recarregue a página. O endereço terá este formato, com o seu nome de usuário:

    https://SEU-USUARIO.github.io/simulador-pju/

### 4. Conferir antes de divulgar

- Abra o endereço no computador e no celular.
- Troque a vigência, o cargo e a regra de aposentadoria e veja se os valores mudam.
- Teste os links de e-mail e do Substack.

## Alternativa: linha de comando

Com o Git instalado e o repositório vazio já criado, execute na pasta dos arquivos:

```bash
git init
git add index.html README.md
git commit -m "Publica o simulador salarial do PJU"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/simulador-pju.git
git push -u origin main
```

Depois, siga a etapa 3.

## Como atualizar

1. No repositório, abra `index.html` e clique no lápis para editar, ou envie uma nova versão com o mesmo nome.
2. Clique em **Commit changes**. O site é republicado automaticamente.

Trechos que mudam com a legislação:

| O que mudar | Onde está no `index.html` |
|---|---|
| Vencimentos, CJ e FC | `const TAB` (A: analista; T: técnico; X: auxiliar) |
| Vigências exibidas | `const COL` |
| Faixas e deduções do PSS | `const FX` |
| Faixas e deduções do INSS | `function inss` |
| Teto do RGPS | `RGPS=8475.55` |
| Tabela do IR, desconto simplificado e redução | `function ir` |
| Dedução por dependente no IR | `189.59`, nas funções `ativo`, `ativoC`, `apos` e `aposC` |
| Parcela isenta a partir dos 65 anos | `1903.98`, nas funções `apos` e `aposC` |
| Salário mínimo, piso do provento | `1621`, nas funções `apos` e `aposC` |
| Auxílio-alimentação, assistência pré-escolar e teto constitucional iniciais | `const DEF`, campos `alim`, `vpre` e `teto` |
| Situação do Veto nº 45/2025 | Seção "Base legal e limites" e aviso que começa com "Esta coluna depende" |
| Data de conferência dos parâmetros | Rodapé |

## Domínio próprio (opcional)

1. Em **Settings** e **Pages**, preencha **Custom domain**.
2. No provedor do domínio, crie um registro `CNAME` do subdomínio apontando para `SEU-USUARIO.github.io`.
3. Quando a opção ficar disponível, marque **Enforce HTTPS**.

## Se algo não funcionar

| Sintoma | O que verificar |
|---|---|
| Erro 404 | O arquivo se chama `index.html` e está na raiz, e a pasta escolhida foi **/(root)** |
| A versão antiga continua aparecendo | Aguarde alguns minutos e recarregue com Ctrl + F5 |
| A opção Pages não funciona | O repositório está público, ou o seu plano permite Pages em repositório privado |
| O site não é publicado | A aba **Actions** mostra o andamento e os erros |

## Privacidade

Os dados digitados são processados e guardados apenas no navegador do visitante. Os acessos são contados pelo [GoatCounter](https://www.goatcounter.com/) (conta `simulador-pju`), sem cookies; o painel fica em https://simulador-pju.goatcounter.com. A contagem só é ativada no endereço do GitHub Pages. A página carrega fontes do Google Fonts, que recebe os dados técnicos comuns a qualquer acesso, como o endereço IP. Não publique contracheques nem outros documentos pessoais no repositório.

## Base legal

- Lei nº 11.416/2006
- Lei nº 8.647/1993 e art. 40, § 13, da Constituição (somente cargo em comissão)
- Lei nº 15.292/2025
- Lei nº 15.293/2025 e Veto nº 45/2025, rejeitado pelo Congresso Nacional em 17/12/2026
- Emenda Constitucional nº 103/2019
- Lei nº 15.270/2025
- Portaria Interministerial MPS/MF nº 13/2026
- Portaria Conjunta nº 1/2026 (auxílio-alimentação e assistência pré-escolar do PJU)

Parâmetros conferidos em 20/12/2026.
