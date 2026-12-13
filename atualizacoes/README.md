# CampoX 360: abrir rota no Google Maps ou no Waze

Correção em revisão. Aplique `git apply --check atualizacoes/rotas-google-maps-waze.patch` e `git apply atualizacoes/rotas-google-maps-waze.patch` na raiz da fonte extraída, ajustando o caminho para o arquivo de patch conforme onde ele foi salvo. Base validada: o ZIP `CampoX360-Pronto-para-GitHub.zip` do commit `3a7c72ee93117636bae3ff4ce6c338c9ff04a34f`. O ZIP original não foi substituído.

O seletor oferece Google Maps e Waze de forma explícita; os links recebem só as coordenadas de destino. O executável `dart test/navegacao_destino_offline.dart` passou as 10 verificações offline no código exato do ZIP. Não é validação ponta a ponta da v10 hospedada, que segue sem alteração. Antes de publicar, reaplicar no código correspondente à homologação atual e testar os dois botões em dispositivo.
