# Ciclo de vida de uma Activity

**Android** · Java · USJT

O que acontece com a primeira tela de um aplicativo quando a segunda se abre? Este exercício registra as chamadas do Android no Logcat para acompanhar a mudança de estado das duas telas.

## Roteiro de estudo

1. Abra [MainActivity.java](app/src/main/java/br/com/usjt/ciclo_de_vida/MainActivity.java) e localize o método `ir`, que inicia a troca de tela.
2. Compare os métodos de [SegundaActivity.java](app/src/main/java/br/com/usjt/ciclo_de_vida/SegundaActivity.java) com os da tela inicial.
3. Depois de corrigir os pontos abaixo, filtre o Logcat pela etiqueta `ciclo de vida`. Compare as mensagens ao avançar, voltar e reabrir o aplicativo.

## Antes de compilar

A [configuração original](app/build.gradle) usa o SDK 28. As duas classes declaram `onResume` com colchetes em vez de parênteses. Na primeira tela, o tipo `Intent` também aparece com inicial minúscula. O código conserva o estado do exercício de aula.

[Todos os projetos públicos](https://github.com/estevandias/estevandias.github.io#projetos) · [Envio de mensagens entre telas](https://github.com/estevandias/HelloWordUSJTADS3AN-MCA#readme)
