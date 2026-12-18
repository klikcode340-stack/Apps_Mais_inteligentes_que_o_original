# CalcCaderno

Aplicativo de cálculos e atividades de matemática, com uma versão Android (APK) e uma versão web instalável (PWA).

## Versões disponíveis neste repositório

### Android
- Arquivo: [calccaderno-v1.0.36-10.apk](./calccaderno-v1.0.36-10.apk)
- Baixe o APK em um dispositivo Android e abra o arquivo para iniciar a instalação.
- Se o Android solicitar, autorize a instalação de aplicativos desta fonte.
- O APK é destinado a dispositivos Android; não é instalável no Windows, iOS ou diretamente em navegadores.

### Versão web instalável (PWA)
O pacote web fornecido separadamente contém:
- `index.html` — interface do CalcCaderno.
- `manifest.json` — identificação e configurações de instalação.
- `sw.js` — service worker e cache para recursos offline.
- `icon-192.png` e `icon-512.png` — ícones do aplicativo.

Para disponibilizar a PWA em diferentes dispositivos, publique esses cinco arquivos juntos em um serviço de hospedagem estática com HTTPS. Depois, abra o endereço no navegador compatível e use a opção **Instalar aplicativo** ou **Adicionar à tela inicial**.

- **Android:** Chrome ou outro navegador compatível; escolha instalar/adicionar à tela inicial.
- **Windows:** Edge ou Chrome; use o ícone de instalação na barra de endereço ou o menu do navegador.
- **iPhone/iPad:** abra no Safari e use **Compartilhar → Adicionar à Tela de Início**. O suporte a recursos pode variar.
- **Outros sistemas:** use um navegador compatível com Progressive Web Apps (PWA).

A instalação PWA depende de a versão web estar hospedada corretamente em HTTPS. Abrir o `index.html` diretamente como arquivo local não habilita todos os recursos de instalação/offline.

## Qual versão baixar?

| Dispositivo | Versão indicada |
|---|---|
| Celular ou tablet Android | APK ou PWA |
| Windows | PWA |
| iPhone/iPad | PWA pelo Safari |
| Linux/ChromeOS | PWA em navegador compatível |

## Observação sobre o estado do repositório

O APK Android permanece preservado. O pacote PWA foi fornecido como ZIP separado; seus arquivos ainda precisam ser adicionados ao repositório e publicados em hospedagem HTTPS para que exista um link de instalação web.

