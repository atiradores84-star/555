# Créditos Fun (app fictício, sem dinheiro real)

App Android independente (Kotlin + Jetpack Compose). Saldo 100% fictício, offline, sem permissões,
sem Pix/depósito/saque/pagamento.

## Como gerar o APK
1. Instale o Android Studio (Koala ou mais novo, com JDK 17 embutido).
2. File > Open > selecione a pasta `CreditosFun`. Aguarde o Gradle Sync
   (o Android Studio baixa o Gradle 8.7 e as dependências na primeira vez — precisa de internet só nessa etapa).
3. APK de teste: Build > Build Bundle(s) / APK(s) > Build APK(s).
   Saída: `app/build/outputs/apk/debug/app-debug.apk`
4. Instale no celular (depuração USB, ou copie o APK e permita "fontes desconhecidas").

Pelo terminal (depois do 1º sync, ou gerando o wrapper com `gradle wrapper`):
`./gradlew assembleDebug`

## Uso
- Saldo inicial: 1.000 créditos fictícios. "＋ Adicionar créditos" na tela inicial.
- Admin: botão 🛠️ Admin. Senha inicial `admin123` (troque no painel).
  Lá: adicionar, remover, definir e zerar saldo; listar/criar/excluir usuários; criar usuários de teste.
- Aviso "CRÉDITOS FICTÍCIOS • SEM VALOR REAL" fixo em todas as telas.
