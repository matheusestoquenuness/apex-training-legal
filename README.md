# Ápex Training — documentos legais

Site estático que hospeda a **Política de Privacidade** do app
[Ápex Training](https://apps.apple.com/app/id1669121479) (Estoque Apps).

## URLs

| Endereço | Host | Papel |
| --- | --- | --- |
| https://apex-training-83ccd.web.app | Firebase Hosting | **Canônico** — é o cadastrado no App Store Connect |
| https://matheusestoquenuness.github.io/apex-training-legal/ | GitHub Pages | Espelho, republica sozinho a cada `push` |

O endereço canônico vai no App Store Connect em
*Informações do app → Privacy Policy URL*. Use sempre o mesmo, para as duas
cópias nunca divergirem aos olhos de quem lê.

## Como atualizar

1. Edite `index.html`.
2. Atualize a data em **dois** lugares: o `<p class="updated">` no topo e o
   texto do rodapé.
3. Publique nos dois hosts:

```sh
git commit -am "atualiza política" && git push   # GitHub Pages, automático
firebase deploy --only hosting                    # Firebase, manual
```

O cache do Firebase é de 5 minutos (`max-age=300`), então a mudança aparece
quase na hora. O GitHub Pages leva ~1 minuto para reconstruir.

> O `index.html` fica na **raiz** de propósito: o GitHub Pages só serve a
> partir da raiz ou de `/docs`. Por isso o `firebase.json` usa `"public": "."`
> com uma lista de `ignore` que exclui `.git/**` — sem essa linha o deploy
> publica o repositório git inteiro na web.

## Manter em sincronia com o app

O app tem uma versão condensada da mesma política em
`lib/pages/privacy_policy_page.dart` (repositório `apex-training`, privado).
Ao mudar algo material aqui, revise aquele arquivo e a constante `_updatedAt`
antes da próxima submissão à App Store.

Este repositório é público de propósito: a Apple exige que a URL da política
de privacidade seja acessível sem login. Ele contém apenas a página legal —
nenhum código do app.
