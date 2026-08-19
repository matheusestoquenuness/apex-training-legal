# Ápex Training — documentos legais

Site estático que hospeda a **Política de Privacidade** do app
[Ápex Training](https://apps.apple.com/app/id1669121479) (Estoque Apps).

**URL pública:** https://matheusestoquenuness.github.io/apex-training-legal/

Este é o endereço cadastrado no App Store Connect em
*Informações do app → Privacy Policy URL*.

## Como atualizar

1. Edite `index.html`.
2. Atualize a data em **dois** lugares: o `<p class="updated">` no topo e o
   texto do rodapé.
3. `git commit` e `git push`. O GitHub Pages republica em ~1 minuto.

## Manter em sincronia com o app

O app tem uma versão condensada da mesma política em
`lib/pages/privacy_policy_page.dart` (repositório `apex-training`, privado).
Ao mudar algo material aqui, revise aquele arquivo e a constante `_updatedAt`
antes da próxima submissão à App Store.

Este repositório é público de propósito: a Apple exige que a URL da política
de privacidade seja acessível sem login. Ele contém apenas a página legal —
nenhum código do app.
