# Explica oc

[Português](#português) | [English](#english)

## Português

Página que explica comandos `oc` do OpenShift pedaço por pedaço, em português, no estilo do explainshell.com.

Você cola um comando e vê o que a documentação oficial diz de cada subcomando, argumento e flag, com a fonte de cada texto.

### Como usar

1. Baixe o `index.html`.
2. Abra no navegador.

Não precisa instalar nada e funciona sem internet. Nenhum comando é executado.

Para clonar e abrir no Linux:

```
git clone git@github.com:goodtuxx/explain-OpenShift.git
xdg-open explain-OpenShift/index.html
```

### O que tem

- Documentação do OpenShift 4.18 e 4.22
- Textos em português ou no inglês original
- Opção de ver só o que está na documentação da Red Hat
- Exemplos oficiais separados por temas de estudo para a EX280
- Busca na lista de comandos

### Limites

- A tradução para o português não é oficial. Na dúvida, vale o texto original.
- A lista de flags não é completa. Para conferir, use `oc <comando> --help`.
- Algumas flags aparecem nos exemplos da documentação, mas sem descrição. A página avisa quando isso acontece.

### Fontes e licenças

- [Documentação do OpenShift](https://github.com/openshift/openshift-docs): Apache 2.0
- [Documentação do Kubernetes](https://github.com/kubernetes/website) 1.31 e 1.35: CC BY 4.0
- [Fontes Red Hat Display, Text e Mono](https://github.com/RedHatOfficial/RedHatFont): SIL OFL 1.1

Os textos foram extraídos, reorganizados e traduzidos para o português.

Projeto pessoal de estudo, sem vínculo com a Red Hat.

---

## English

A page that explains OpenShift `oc` commands piece by piece, in the style of explainshell.com.

Paste a command and see what the official documentation says about each subcommand, argument and flag, with the source of each text.

The interface is in Portuguese. Documentation texts can be switched to the original English in the "Idioma da documentação" menu.

### How to use

1. Download `index.html`.
2. Open it in your browser.

There is nothing to install and it works offline. No command is ever executed.

To clone and open it on Linux:

```
git clone git@github.com:goodtuxx/explain-OpenShift.git
xdg-open explain-OpenShift/index.html
```

### What is included

- OpenShift 4.18 and 4.22 documentation
- Texts in Portuguese or in the original English
- Option to show only what is in the Red Hat documentation
- Official examples grouped by EX280 study topics
- Search across the command list

### Limitations

- The Portuguese translation is not official. When in doubt, the original text prevails.
- The flag list is not complete. To check, use `oc <command> --help`.
- Some flags appear in the documentation examples without a description. The page says so when that happens.

### Sources and licenses

- [OpenShift documentation](https://github.com/openshift/openshift-docs): Apache 2.0
- [Kubernetes documentation](https://github.com/kubernetes/website) 1.31 and 1.35: CC BY 4.0
- [Red Hat Display, Text and Mono fonts](https://github.com/RedHatOfficial/RedHatFont): SIL OFL 1.1

The texts were extracted, reorganized and translated into Portuguese.

Personal study project, not affiliated with Red Hat.
