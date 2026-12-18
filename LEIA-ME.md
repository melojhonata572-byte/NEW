# Futsal 3D (beta) - gerar o APK

## Jeito mais fácil (sem instalar nada)
1. Crie uma conta grátis em github.com e um repositório novo (pode ser privado).
2. Envie todo o conteúdo desta pasta para o repositório (botão "Add file > Upload files"). Inclua a pasta .github.
3. Abra a aba "Actions", escolha "Build APK" e clique em "Run workflow".
4. Quando terminar (uns 5 a 10 minutos), abra a execução e baixe o arquivo "futsal3d-beta-apk" no fim da página.
5. Descompacte e instale o app-debug.apk no celular (permita instalar de fontes desconhecidas).

## Jeito local (com Android Studio)
1. Baixe https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js e salve como www/three.min.js
2. npm install
3. npx cap add android
4. npx cap sync android
5. npx cap open android e use Build > Build APK(s)

O APK gerado é de teste (debug). Para publicar na Play Store é preciso assinar o app.
