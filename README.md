# Cadastro de conteúdos com notificações

Aplicativo acadêmico Android em Java com cadastro/listagem SQLite, menu de opções e notificação quando o total salvo atinge múltiplos de dez.

## Requisitos

- Android Studio com suporte ao Android Gradle Plugin usado pelo projeto
- JDK 17
- SDK Android compile/target 34
- Emulador Android ou aparelho com depuração USB

## Configuração Android

- Linguagem principal: Java
- SDK: compile/target 34
- SDK mínimo: API 24
- Java/JVM: 17

## Funcionalidades

- Cadastro e listagem de conteúdos
- Persistência SQLite
- Menu compartilhado
- Notificação a cada múltiplo de dez
- Canal de notificação
- Permissão no Android 13+

## Estrutura principal

- `app/src/main/java/.../ui — Activities`
- `app/src/main/java/.../db/DatabaseHelper.java — SQLite`
- `app/src/main/java/.../utils/NotificacaoHelper.java — canal e notificação`
- `app/src/main/AndroidManifest.xml — componentes/permissões`

## Como usar

No app: cadastre conteúdos, veja a lista e receba notificação quando o total atingir múltiplos de dez. Menu de opções nas telas principais.

## Abrir e executar

1. No Android Studio, abra a pasta `Thomas_Rangel_Bugs_Entrega_Android_Opcoes_Notificacao`.
2. Aguarde a sincronização do Gradle.
3. Selecione um emulador ou aparelho com API 24 ou superior.
4. Execute a configuração `app`.

## Build pelo wrapper no Windows

Na raiz Android indicada acima:

```powershell
.\gradlew.bat assembleDebug
```

O APK de depuração é produzido pela tarefa padrão `assembleDebug` dentro da árvore `app/build/outputs/apk/debug/`.

## Testes

```powershell
.\gradlew.bat test
```

Também valide manualmente criação, leitura, edição, exclusão, rotação de tela e persistência após reiniciar o aplicativo.

## Dados e segurança

- Os dados são locais ao dispositivo; desinstalar o aplicativo pode removê-los.
- Credenciais de demonstração presentes no código não constituem autenticação segura para produção.

## Limitações

- A notificação só é disparada após uma inserção que leve o total a múltiplo de dez.
- No Android 13+, o usuário pode negar a permissão.
- O README interno registra que o pacote original pode não conter `gradle-wrapper.jar`; nesse caso sincronize pelo Android Studio.

## Repositório

[thomasrangelbugs/android-crud-notifications](https://github.com/thomasrangelbugs/android-crud-notifications)

## Autor

**Thomas Rangel Bugs** — [github.com/thomasrangelbugs](https://github.com/thomasrangelbugs)
