# Meu Primeiro App — Expo Go
 
Projeto desenvolvido durante a primeira aula prática com o professor, como introdução ao desenvolvimento mobile com **React Native** e **Expo Go**.
 
---
 
## Sobre o Projeto
 
Primeiro contato com o Expo, criando uma tela simples com logo, textos e um botão que exibe um alerta nativo. O app roda em Android, iOS e Web a partir do mesmo código.
 
---
 
## O que foi visto em aula
 
- Como criar um projeto com Expo
- Estrutura básica de um componente React Native
- Uso do aplicativo Expo Go para visualizar o app no celular em tempo real
- Estilização com `StyleSheet`
- Componentes fundamentais do React Native
---
 
## Componentes utilizados
 
| Componente | Para que serve |
|------------|----------------|
| `View` | Container principal — equivale a uma `<div>` |
| `Text` | Exibir textos na tela |
| `Image` | Exibir imagens locais com `require()` |
| `TouchableOpacity` | Botão com efeito de opacidade ao toque |
| `StatusBar` | Controla a barra de status do celular |
| `Alert` | Caixa de diálogo nativa do sistema |
| `Platform` | Detecta se o app roda em iOS, Android ou Web |
 
---
 
## Conceitos introduzidos
 
### StyleSheet
 
Estilos escritos em JavaScript, com sintaxe parecida com CSS mas usando camelCase:
 
```javascript
const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#820AD1",
    alignItems: "center",
    justifyContent: "center",
  }
});
```
 
### Platform.OS
 
Permite executar código diferente dependendo do sistema operacional:
 
```javascript
if (Platform.OS === "web") {
  alert("mensagem");        // navegador
} else {
  Alert.alert("mensagem");  // iOS / Android
}
```
 
---
 
## Estrutura do Projeto
 
```
meu-app/
├── assets/
│   └── nubank-logo.png   # Imagem carregada localmente
├── App.js                # Componente principal
├── app.json              # Configurações do Expo
└── package.json          # Dependências
```
 
---
 
## Como Rodar
 
### Pré-requisitos
 
- [Node.js](https://nodejs.org/) instalado
- Aplicativo **Expo Go** no celular ([Android](https://play.google.com/store/apps/details?id=host.exp.exponent) / [iOS](https://apps.apple.com/app/expo-go/id982107779))
### Passo a passo
 
```bash
# 1. Instalar o Expo CLI globalmente
npm install -g expo-cli
 
# 2. Instalar as dependências do projeto
npm install
 
# 3. Iniciar o servidor de desenvolvimento
npx expo start
```
 
Após iniciar, escaneie o **QR Code** exibido no terminal com o app Expo Go.
 
---
 
## Dependências
 
```json
{
  "expo": "~50.0.0",
  "react": "18.2.0",
  "react-native": "0.73.0",
  "expo-status-bar": "~1.11.1"
}
```
 
---
 
## Observações
 
Este projeto foi criado junto com o professor como primeiro contato com o Expo. O código pode conter pequenos erros propositais ou corrigidos durante a aula, fazendo parte do processo de aprendizado.
