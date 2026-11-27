# CONTEXTO DA SESSÃO

- **Última atualização:** 2026-11-26 23:03
- **Sessão nº:** 1
- **Status geral:** pronto para revisão

## 1. Objetivo da tarefa
Revisar o [README.md](README.md) com a skill `criar-doc`: reorganizar as anotações de Linux, corrigir erros técnicos e deixar o texto claro para quem está aprendendo a usar o terminal.

## 2. Já feito ✅
- [README.md](README.md) reescrito: introdução, índice com links, 3 diagramas Mermaid (udev, escolha do atributo udev, criação de serviço systemd), seções reorganizadas e linguagem revisada.
- Erros técnicos corrigidos. Os principais:
  - curingas (`[a,z]` casa com a vírgula; `{conf, old}` com espaço não expande);
  - `apt update`, `dpkg` e `mv`;
  - `Type=oneshot`, cuja explicação do `RemainAfterExit` estava invertida;
  - `*` no `ExecStart`;
  - comentário no fim da linha do `.service`;
  - `ProtectHome` e `ProtectSystem`;
  - `After=`;
  - `kill` com processo suspenso;
  - `colout`, que não existe no apt;
  - título "Ethernet" da seção de nmcli, que só tratava de Wi-Fi.
- As 4 imagens da pasta [imagens/](imagens/) viraram blocos de texto copiáveis no README.
- Comandos e afirmações testados no WSL `Ubuntu-24.04`: curingas, mkdir, chmod, scripts, sudoers, systemd e sinais. Tudo o que os testes criaram no WSL foi desfeito.

## 3. Em andamento 🔧
- Nenhum. A revisão foi entregue e aguarda a leitura do usuário.

## 4. Próximos passos (planejado) 📋
1. Usuário decide se apaga a pasta [imagens/](imagens/), que o README não usa mais.
2. Usuário responde a dúvida da seção 7 sobre o hotspot e, se preciso, ajustar "Trocar de rede quando o acesso é pelo hotspot" no README.
3. Usuário faz o commit do README.md (e deste arquivo, se quiser) pelo cliente git dele.

## 5. Decisões e raciocínio 🧠
- Mantido um README único, em vez de dividir em arquivos, porque o usuário pediu a revisão do README e o repositório é de anotações.
- Imagens trocadas por texto para o leitor poder copiar os comandos e o script.
- Público: quem já tem o Linux instalado e está aprendendo o terminal, com foco em robótica (Arduino, ESP32, ROS).
- Não testados por falta de hardware ou serviço no WSL: regras udev, nmcli, SSH, ACL com o pacote `acl` (só o `ls -l` com ACL foi testado, via xattr), pip/pipx do colout.

## 6. Estado do projeto / ambiente
- Arquivos-chave: [README.md](README.md) (único documento), [Ubuntu/](Ubuntu/) (Guia Foca em PDF e HTML), [imagens/](imagens/) (sem uso agora), [LICENSE](LICENSE) (MIT).
- Branch `main`, remoto `github.com/marcospontoexe/Linux`. Alterações não commitadas: README.md e CONTEXTO.md.
- O git não está no PATH; o usuário commita por outro cliente.

## 7. Bloqueios e pendências ⚠️
- O README original dizia para não usar `nmcli connection up` pelo hotspot porque "a sessão cai", mas o `connection down` recomendado também derruba a sessão. Falta saber do usuário qual problema ele viu com o `up`. O texto atual mantém a recomendação dele sem afirmar o motivo.
- Decidir o destino da pasta [imagens/](imagens/).

## 8. Comandos úteis
- Testar comandos no Linux local: `wsl.exe -d Ubuntu-24.04 -u root -- bash -c "comando"`.
- Pré-visualizar o README no VS Code: `Ctrl+Shift+V`.

## 9. Como retomar
Leia este arquivo e continue a partir da seção 4, começando pelas pendências da seção 7.
