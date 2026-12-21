# Página pública de privacidade

`index.html` e `styles.css` formam uma página estática independente. Hospede os dois arquivos juntos em uma URL HTTPS pública. A página não usa JavaScript, fontes externas ou ferramentas de análise.

Antes de publicar:

1. Substitua os campos `[INSERIR NOME OU IDENTIFICAÇÃO DO RESPONSÁVEL ANTES DE PUBLICAR]` e `[INSERIR E-MAIL DE CONTATO ANTES DE PUBLICAR]` em `index.html` pelos dados reais.
2. Revise o texto conforme os anúncios, compras, serviços e provedor de hospedagem efetivamente usados na versão publicada.
3. Após publicar, informe a URL HTTPS em `Assets/_VoidHunters/Resources/MonetizationSettings.asset` (`privacyPolicyUrl`) e o mesmo e-mail em `privacyContactEmail`. O botão “Versão online” do jogo aparecerá automaticamente.
4. Confirme a URL no cadastro do aplicativo nas lojas e nos serviços de anúncios, quando aplicável.
5. Copie `Docs/app-ads.txt` para a **raiz do domínio do desenvolvedor**, confirme a linha com o trecho personalizado mostrado no AdMob e informe esse domínio na ficha do aplicativo na loja. O arquivo precisa responder em `/app-ads.txt`, não apenas dentro de `/privacy-policy/`.

Para testar localmente, abra `index.html` no navegador. Para publicar, envie a pasta inteira, preservando o caminho relativo de `styles.css`.
