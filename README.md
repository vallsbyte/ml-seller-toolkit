<div align="center">

# 🧰 ml-seller-toolkit

```
$ ls ~/toolkit
ml-sku-extractor/   ml-reversa-autofill/   ml-abrir-precos/
ml-catalog-bot/     ml-sgp-bridge/         fechar-guia-ponto/
```

**Canivete suíço de automações para quem opera a Central de Vendedores do Mercado Livre.**

![Chrome](https://img.shields.io/badge/Chrome_Extensions-MV3-4285F4?style=flat-square&logo=googlechrome&logoColor=white&labelColor=0d1117)
![JS](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black&labelColor=0d1117)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white&labelColor=0d1117)

</div>

---

## `> módulos`

| módulo | tipo | o que faz |
|---|---|---|
| 🔎 **ml-sku-extractor** | extensão | cola um texto qualquer e extrai todos os SKUs/IDs de anúncio (`#XXXXXXXX`) |
| ↩️ **ml-reversa-autofill** | extensão | preenche autorizações de logística reversa a partir dos dados da reclamação |
| 💲 **ml-abrir-precos** | extensão | abre em abas todos os links "Alterar preço" da página para editar em lote |
| 🗂️ **ml-catalog-bot** | bot | recusa em massa correspondências de catálogo indevidas nos anúncios |
| 🔗 **ml-sgp-bridge** | bot | captura os dados do cliente da venda e cola no sistema de gestão (SGP) |
| ⌨️ **fechar-guia-ponto** | extensão | aperta `.` e fecha a aba, ignorando campos de texto (atalho de produtividade) |

## `> filosofia`

```
cada clique repetido é um bug no processo.
```

As ferramentas são pequenas, isoladas e de propósito único. Cada uma resolve uma dor real do dia a dia de operação e economiza horas por semana.

## `> stack`

`Chrome Extensions (Manifest V3)` · `content scripts` · `chrome.storage` · `Node.js` · `Playwright`

---

<sub>🔒 vitrine · código privado porque é ferramenta interna de operação.</sub>
