# Music Flow · v1.0

Biblioteca musical pessoal, sem anúncios próprios e sem dependências de terceiros. Aplicativo web progressivo (PWA) estático, em português.

## Publicação gratuita no GitHub Pages

1. Crie um repositório novo chamado `music-flow` no GitHub.
2. Extraia o ZIP. Envie **os arquivos de dentro da pasta music-flow** para a raiz do repositório (Add file > Upload files > Commit changes).
3. Abra Settings > Pages. Em Build and deployment, escolha Deploy from a branch, branch `main`, pasta `/ (root)` e Save.
4. Abra o endereço exibido pelo GitHub Pages. O endereço típico é `https://SEU-USUARIO.github.io/music-flow/`.
5. No Chrome do Android, abra o endereço e use o menu > Instalar app ou Adicionar à tela inicial, conforme disponível.

O repositório contém apenas código. Não envie músicas particulares nem chaves de API ao GitHub. A disponibilidade do GitHub Pages e a visibilidade do repositório dependem de sua conta.

## Teste local (computador com Python)

Abra um terminal dentro da pasta extraída e execute:

```sh
python -m http.server 8000
```

Abra `http://localhost:8000/` no navegador. Não use apenas file:// para testar o modo offline. Service workers precisam de HTTPS ou localhost.

## Como usar

- Importar: escolha arquivos de áudio próprios ou autorizados. Se o nome estiver no formato `Artista - Faixa.mp3`, o aplicativo separa título e artista. Os metadados podem ser editados em Opções.
- Biblioteca: pesquise pelo título, artista ou tags. Use o coração para favoritar e o botão + para organizar playlists.
- Links: adicione um URL HTTPS direto de áudio autorizado ou um link do YouTube. Links do YouTube são atalhos para reprodução oficial, não faixas do player interno. Não há extração de áudio, bloqueio de anúncios ou download de vídeos.
- Offline: os arquivos importados são guardados no IndexedDB. Para áudio remoto autorizado, use Opções > Guardar áudio autorizado offline (o servidor precisa permitir CORS e downloads). Não limpe os dados do site sem manter os originais.
- Letras: abra as opções de uma faixa e edite ou importe um arquivo LRC/TXT autorizado. Exemplo de sintaxe LRC: `[00:12.30] Minha primeira linha`.
- Equalizador: em Ajustes, use cinco bandas, de -12 a +12 dB. Disponível para áudio local; links remotos reproduzem sem equalização.
- Explorar: recomendações locais por correspondência de tags, título, artista, favoritos e frequência de reprodução. Não é um modelo de IA generativa.
- Reprodução em segundo plano: Media Session API integra controles do sistema quando suportada. A reprodução com tela bloqueada depende do navegador, SO e economia de bateria; não é garantida. O service worker mantém a interface offline, não executa áudio sozinho.

## Arquitetura

- `index.html`: interface responsiva e estilos.
- `app.js`: player, gerenciamento da biblioteca, playlists, favoritos, letras LRC, equalizador Web Audio, recomendações e integração Media Session.
- `manifest.webmanifest`: instalação PWA.
- `sw.js`: cache da interface para navegação offline após a primeira abertura online bem-sucedida.
- `icon.svg` e ícones PNG: identidade do aplicativo.

O armazenamento é por navegador e origem, sem login, sincronização ou backend. Não há catálogo comercial incluído. O navegador pode remover os dados locais sob pressão de armazenamento; mantenha os originais.

## Próximas versões

1. Validar no celular real (reprodução com tela bloqueada, formatos de áudio, instalação e modo offline).
2. Adicionar um catálogo autorizado ou independente, conforme termos de uso, com busca e metadados.
3. Integrar Gemini via backend/proxy autenticado para recomendações inteligentes; nunca publicar chaves privadas no JavaScript ou GitHub.
4. Login, sincronização de playlists e backup opcional.

## Validação desta entrega

A sintaxe JavaScript do aplicativo e do service worker foi verificada com Node.js. O teste de navegação automatizado não pôde ser executado porque o navegador do ambiente bloqueia a abertura de localhost. Assim, os fluxos de áudio, armazenamento, PWA e tela bloqueada precisam de validação funcional no dispositivo final. Nenhuma música comercial é distribuída no pacote.