# Calendário Escolar 2027 · Planner da Gestão

Página única hospedada no GitHub Pages. Usa o **mesmo Firebase e os mesmos logins** do Agendamento de Espaços.

- **Todos os servidores** veem sem login: painel *Hoje na Escola*, calendário do ano e do mês, compromissos, contagem de dias letivos e aniversariantes.
- **Administrador, Direção, Vice-direção e Supervisão** entram com o e-mail e a senha do Agendamento e cadastram, editam e excluem eventos. Tudo aparece na hora para todos.
- Se a pessoa já estiver logada no Agendamento no mesmo navegador, ela já entra logada no Calendário, porque os dois ficam no mesmo endereço `luanadias-dev.github.io`.

## O que já vem pronto (Resolução SEE nº 5.328/2026)
- Férias, ano escolar e ano letivo, trimestres, semestres, dias escolares, recessos e feriados nacionais (Art. 4º)
- Períodos do Conselho de Classe e das reuniões de pais, com lembretes (Art. 4º, X a XIII, e Art. 7º)
- Datas e semanas de relevância do Art. 5º, com mais 42 datas comemorativas
- **31/08: Aniversário de Uberlândia (feriado municipal)**. Com ele, o ano fica com **199 dias letivos**, e o calendário avisa que falta 1 dia até cadastrar a reposição (tipo *Sábado letivo / reposição*).
- Contagem automática de dias letivos: total, por trimestre, por semestre, por mês e por dia da semana (referência de 40 por dia, Art. 3º)

## Tipos de evento e efeito na contagem
| Tipo | Efeito |
|---|---|
| Evento, Reunião, Formação, Avaliação, Prazo, Data comemorativa | Só aparece no calendário |
| Feriado municipal, Recesso / ponto facultativo | Tira o dia da contagem de dias letivos |
| Dia escolar (sem aula) | Vira dia escolar e sai da contagem |
| Sábado letivo / reposição | Conta como dia letivo |

## Instalação
1. **Regras do Firebase:** em Firebase › Firestore › *Regras*, apague tudo, cole o `firestore.rules` **novo** (versão 1.6, que vai na pasta do agendamento) e clique em *Publicar*. Antes, confira se as regras que estão hoje no console são iguais à versão 1.3 que estava no seu computador. Se você mudou alguma coisa direto no console, junte as mudanças.
2. **GitHub:** crie o repositório público `calendario-escolar`, envie o `index.html` e ative *Settings › Pages › Deploy from a branch › main / (root)*. O endereço será `https://luanadias-dev.github.io/calendario-escolar/`.
3. **Perfis:** no Agendamento, aba *Usuários*, o administrador muda o perfil da direção para **Direção** e o da vice-direção para **Vice-direção**. A supervisão continua como **Supervisão**. A pessoa precisa ter o e-mail confirmado.
4. **Configurações** (aba que só aparece para a gestão): nome da escola e link da aba *Aniversariantes* (veja abaixo).
5. Coloque o link do calendário no Mural Virtual.

## Aniversariantes
Os aniversários vêm da planilha do **Cadastro de Servidores** (Apps Script). O formulário ganhou o campo *Data de nascimento*, e a planilha mantém sozinha a aba **Aniversariantes**, só com o primeiro nome, o último sobrenome e o dia/mês dos servidores ativos.
1. Na planilha: *Arquivo › Compartilhar › Publicar na web*.
2. Em *Link*, escolha **somente a aba "Aniversariantes"** e o formato **Valores separados por vírgula (.csv)**. Clique em *Publicar*.
3. Copie o link e cole no Calendário, em *Configurações › Link da aba Aniversariantes*.

> Publique **só** a aba Aniversariantes, nunca o documento inteiro, porque a aba Cadastro tem CPF e telefones. O Google leva alguns minutos para atualizar o conteúdo publicado.

## Endereços úteis
- `?aba=ano`, `?aba=mes`, `?aba=agenda`, `?aba=letivos`, `?aba=aniv`: abre direto numa seção
- `?data=2027-03-08`: abre o painel nesse dia
- `?embed=1`: versão sem rodapé, para colocar dentro do Painel Gerencial ou do Mural (iframe)

## Mudar datas fixas do município
No `index.html`, em `CONFIG.datasLocais`. Datas decididas na reunião geral não precisam de código: a gestão cadastra pelo próprio calendário.

---
Desenvolvido por **Iolux** · © 2026 Luana Dias. Todos os direitos reservados.
