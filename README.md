# Explain OpenShift

[Português](#português) | [English](#english)

## Português

Cole um comando `oc` ou `kubectl` e veja o que a documentação oficial diz de cada pedaço: subcomando, argumento, flag, pipe e redirecionamento. É a ideia do [explainshell.com](https://explainshell.com), voltada ao OpenShift e ao Kubernetes.

Acesse: https://goodtuxx.github.io/explain-OpenShift/

### Como usar

Use pelo link acima ou baixe o `index.html` e abra no navegador. Não precisa instalar nada e funciona sem internet. Nenhum comando é executado e o que você cola não sai do seu computador.

Para clonar e abrir no Linux:

```
git clone https://github.com/goodtuxx/explain-OpenShift.git
xdg-open explain-OpenShift/index.html
```

### Compartilhar um comando pelo link

Assim como o [explainshell.com](https://explainshell.com), a página aceita o comando na URL, no parâmetro `cmd`. Ao usar a página, o endereço é atualizado automaticamente, então dá para copiar a barra de endereços para compartilhar exatamente o que você está vendo:

```
https://goodtuxx.github.io/explain-OpenShift/?cmd=kubectl%20get%20pods
```

Outros parâmetros:

| Parâmetro | Valores | O que faz |
|---|---|---|
| `cmd` | qualquer comando `oc` ou `kubectl` | comando a explicar |
| `ver` | `22` (padrão) ou `18` | versão da documentação (OpenShift 4.22/Kubernetes 1.35 ou 4.18/Kubernetes 1.31) |
| `lang` | `pt` (padrão) ou `en` | idioma dos textos da documentação |
| `fontes` | `2` (padrão) ou `1` | `1` mostra só a documentação da Red Hat |

Exemplo com todos os parâmetros:

```
https://goodtuxx.github.io/explain-OpenShift/?cmd=oc%20get%20pods%20-n%20default&ver=18&lang=en&fontes=1
```

Comandos que parecem conter segredos (como `--token`, `--password` ou `--from-literal`) não são colocados na URL.

### O que explica

- Comandos `oc`, com a documentação do OpenShift 4.18 e 4.22
- Comandos `kubectl`, com a referência do Kubernetes 1.31 e 1.35
- Sintaxe do shell (`|`, `>`, `2>&1`, `&&`, `$( )` e outros), com o manual do GNU Bash

Cada explicação mostra a fonte. Os textos podem ser lidos em português ou no inglês original, e dá para ver só o que está na documentação da Red Hat. A página também traz exemplos oficiais por tema e uma busca por comandos.

### Limites

- A tradução para o português não é oficial. Na dúvida, vale o texto original.
- A lista de flags do `oc` não é completa. Para conferir, use `oc <comando> --help`.
- Algumas flags aparecem nos exemplos da documentação, mas sem descrição. A página avisa quando isso acontece.
- Outros programas na mesma linha, como `grep` e `jq`, são identificados, mas não explicados.

### Fontes e licenças

- [Documentação do OpenShift](https://github.com/openshift/openshift-docs): Apache 2.0
- [Documentação do Kubernetes](https://github.com/kubernetes/website): CC BY 4.0
- [Manual do GNU Bash](https://www.gnu.org/software/bash/manual/): trechos curtos citados, GNU FDL 1.3
- [Fontes Red Hat Display, Text e Mono](https://github.com/RedHatOfficial/RedHatFont): SIL OFL 1.1

Os textos foram extraídos, reorganizados e traduzidos para o português.

Projeto pessoal, sem vínculo com a Red Hat, o Kubernetes ou o explainshell.com.

---

## English

Paste an `oc` or `kubectl` command and see what the official documentation says about each piece: subcommand, argument, flag, pipe and redirection. It is the idea behind [explainshell.com](https://explainshell.com), applied to OpenShift and Kubernetes.

Try it: https://goodtuxx.github.io/explain-OpenShift/

### How to use

Use the link above, or download `index.html` and open it in your browser. There is nothing to install and it works offline. No command is ever executed, and what you paste does not leave your computer.

To clone and open it on Linux:

```
git clone https://github.com/goodtuxx/explain-OpenShift.git
xdg-open explain-OpenShift/index.html
```

### Sharing a command by link

Like [explainshell.com](https://explainshell.com), the page accepts the command in the URL, in the `cmd` parameter. As you use the page, the address is updated automatically, so you can copy the address bar to share exactly what you are looking at:

```
https://goodtuxx.github.io/explain-OpenShift/?cmd=kubectl%20get%20pods
```

Other parameters:

| Parameter | Values | What it does |
|---|---|---|
| `cmd` | any `oc` or `kubectl` command | command to explain |
| `ver` | `22` (default) or `18` | documentation version (OpenShift 4.22/Kubernetes 1.35 or 4.18/Kubernetes 1.31) |
| `lang` | `pt` (default) or `en` | language of the documentation texts |
| `fontes` | `2` (default) or `1` | `1` shows Red Hat documentation only |

Example with every parameter:

```
https://goodtuxx.github.io/explain-OpenShift/?cmd=oc%20get%20pods%20-n%20default&ver=18&lang=en&fontes=1
```

Commands that look like they contain secrets (such as `--token`, `--password` or `--from-literal`) are not put in the URL.

### What it explains

- `oc` commands, using the OpenShift 4.18 and 4.22 documentation
- `kubectl` commands, using the Kubernetes 1.31 and 1.35 reference
- Shell syntax (`|`, `>`, `2>&1`, `&&`, `$( )` and others), using the GNU Bash manual

Every explanation shows its source. Texts can be read in Portuguese or in the original English, and you can choose to see only what is in the Red Hat documentation. The page also has official examples by topic and a command search.

The interface is in Portuguese. To read the documentation texts in English, use the "Idioma da documentação" menu.

### Limitations

- The Portuguese translation is not official. When in doubt, the original text prevails.
- The `oc` flag list is not complete. To check, use `oc <command> --help`.
- Some flags appear in the documentation examples without a description. The page says so when that happens.
- Other programs on the same line, such as `grep` and `jq`, are identified but not explained.

### Sources and licenses

- [OpenShift documentation](https://github.com/openshift/openshift-docs): Apache 2.0
- [Kubernetes documentation](https://github.com/kubernetes/website): CC BY 4.0
- [GNU Bash manual](https://www.gnu.org/software/bash/manual/): short quoted excerpts, GNU FDL 1.3
- [Red Hat Display, Text and Mono fonts](https://github.com/RedHatOfficial/RedHatFont): SIL OFL 1.1

The texts were extracted, reorganized and translated into Portuguese.

Personal project, not affiliated with Red Hat, Kubernetes or explainshell.com.
