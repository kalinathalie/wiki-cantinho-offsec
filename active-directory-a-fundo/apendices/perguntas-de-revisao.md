# Perguntas de revisão

Responda antes de abrir cada resposta. Se errar, o capítulo indicado tem a explicação.

<details>

<summary>1. Por que a fronteira de segurança do AD é a floresta, e não o domínio?</summary>

Porque dentro da floresta os SIDs extras de um ticket não são filtrados. Quem controla um domínio fabrica um ticket com o SID de Enterprise Admins e a raiz aceita. (Capítulos [1](../como-o-ad-funciona/o-diretorio.md), [9](../como-o-ad-funciona/trusts.md) e [17](../o-metodo-do-atacante/atravessando-fronteiras.md))

</details>

<details>

<summary>2. Onde ficam as permissões de um objeto, e quem pode lê-las?</summary>

No descritor de segurança do próprio objeto. Por padrão, qualquer usuário autenticado pode ler. (Capítulo [3](../como-o-ad-funciona/permissoes.md))

</details>

<details>

<summary>3. Por que `WriteDacl` deve ser tratado como controle total?</summary>

Porque quem reescreve a DACL concede a si mesmo `GenericAll`. O mesmo vale para `WriteOwner`, em um passo a mais. (Capítulo [3](../como-o-ad-funciona/permissoes.md))

</details>

<details>

<summary>4. Você se adicionou a um grupo e o acesso novo não funcionou. Por quê?</summary>

Os grupos são gravados no PAC quando o TGT é emitido. O ticket que você tem não contém o grupo novo; é preciso um TGT novo. (Capítulo [5](../como-o-ad-funciona/kerberos.md))

</details>

<details>

<summary>5. O KDC verifica se o usuário tem permissão de usar um serviço antes de emitir o ticket?</summary>

Não. Ele emite tickets para qualquer usuário autenticado. A autorização é feita pelo serviço, com base no PAC. (Capítulo [5](../como-o-ad-funciona/kerberos.md))

</details>

<details>

<summary>6. Que chave é preciso para fabricar um TGT? E um ticket para um serviço específico?</summary>

A do `krbtgt` para um TGT (Golden Ticket). A da conta que roda o serviço para um service ticket (Silver Ticket). (Capítulo [5](../como-o-ad-funciona/kerberos.md))

</details>

<details>

<summary>7. Por que uma sessão remota não consegue acessar um terceiro servidor como você?</summary>

Porque o logon de rede não deixa credenciais no destino: o servidor recebeu só um ticket para ele mesmo. É o double hop. (Capítulo [4](../como-o-ad-funciona/credenciais-e-sessoes-de-logon.md))

</details>

<details>

<summary>8. Em RBCD, em que objeto fica a autorização, e por que isso importa?</summary>

No objeto do recurso de destino. Importa porque basta ter escrita sobre aquele objeto para configurá-la, sem ser administrador de domínio. (Capítulo [6](../como-o-ad-funciona/delegacao-kerberos.md))

</details>

<details>

<summary>9. Por que RBCD exige uma conta com SPN, e como conseguir uma?</summary>

Porque S4U2self só é emitido para contas com SPN. Contas de computador têm: use a de uma máquina que você administra, ou crie uma com a cota padrão. (Capítulo [6](../como-o-ad-funciona/delegacao-kerberos.md))

</details>

<details>

<summary>10. O que mudou no BadSuccessor depois da correção?</summary>

O KDC passou a exigir que a conta alvo aponte de volta para a dMSA. O ataque continua possível para quem tem escrita sobre a conta alvo e grava esse vínculo. (Capítulo [7](../como-o-ad-funciona/senhas-gerenciadas.md))

</details>

<details>

<summary>11. Você leu o atributo de senha de uma gMSA e ele veio vazio, sem erro. O que isso significa?</summary>

Que a identidade usada não está na lista de autorizados a obter a senha. (Capítulo [7](../como-o-ad-funciona/senhas-gerenciadas.md))

</details>

<details>

<summary>12. Quais condições tornam um template vulnerável a ESC1?</summary>

Direito de enrollment para o atacante, uso que permita autenticação, o solicitante informa o nome, sem aprovação e sem assinaturas exigidas. (Capítulo [8](../como-o-ad-funciona/certificados.md))

</details>

<details>

<summary>13. Por que um template vulnerável na raiz pode ser abusado a partir de um domínio filho?</summary>

Porque templates e CAs ficam na partição Configuration, que vale para a floresta inteira. (Capítulos [1](../como-o-ad-funciona/o-diretorio.md) e [8](../como-o-ad-funciona/certificados.md))

</details>

<details>

<summary>14. Qual a vantagem de Shadow Credentials sobre redefinir a senha?</summary>

Não altera a senha (o dono não percebe e nada quebra) e continua valendo até alguém limpar o atributo. (Capítulo [8](../como-o-ad-funciona/certificados.md))

</details>

<details>

<summary>15. Se A confia em B, quem acessa os recursos de quem?</summary>

Os usuários de B acessam os recursos de A. O acesso anda ao contrário da confiança. (Capítulo [9](../como-o-ad-funciona/trusts.md))

</details>

<details>

<summary>16. Entre florestas, que SIDs extras sobrevivem à filtragem?</summary>

Só os com RID igual ou maior que 1000, e apenas se o SID History estiver habilitado naquele trust. Os de RID menor que 1000 são sempre removidos. (Capítulo [9](../como-o-ad-funciona/trusts.md))

</details>

<details>

<summary>17. O que é um Foreign Security Principal, e que tipo de acesso externo ele não revela?</summary>

É o representante local de uma conta de outra floresta que foi colocada em um grupo. Ele não revela acessos dados diretamente em ACLs. (Capítulo [9](../como-o-ad-funciona/trusts.md))

</details>

<details>

<summary>18. Com Credential Guard, um TGT encontrado na memória serve para alguma coisa?</summary>

Não fora da máquina. Mas, no local, pode ser usado para pedir service tickets, que são exportáveis. (Capítulo [15](../o-metodo-do-atacante/extracao-de-credenciais.md))

</details>

<details>

<summary>19. Qual a diferença entre desligar os logs do PowerShell e desligar o AMSI?</summary>

Desligar os logs evita o **registro** do que você executa. Desligar o AMSI evita o **bloqueio** pelo conteúdo. (Capítulo [12](../as-defesas/operando-sob-defesa.md))

</details>

<details>

<summary>20. Rodar uma ferramenta em memória a torna invisível?</summary>

Não. Remove a varredura do arquivo da ferramenta. O carregador ainda está no disco, e o comportamento, a memória e os sensores de kernel continuam observando. (Capítulo [12](../as-defesas/operando-sob-defesa.md))

</details>

<details>

<summary>21. Por que uma GPO ligada a um Site pode comprometer o domínio?</summary>

Porque se aplica a todos os computadores das sub-redes do Site, inclusive Domain Controllers, e as configurações rodam como SYSTEM. (Capítulos [2](../como-o-ad-funciona/group-policy.md) e [16](../o-metodo-do-atacante/de-uma-permissao-a-um-acesso.md))

</details>

<details>

<summary>22. Por que o servidor de sincronização com a nuvem é um ativo de nível máximo?</summary>

Porque guarda a credencial de uma conta com direito de replicação no AD local e a de um service principal que redefine senhas na nuvem. (Capítulo [10](../como-o-ad-funciona/identidade-hibrida.md))

</details>

<details>

<summary>23. Por que alguém com a chave AES de uma conta pode não conseguir usá-la?</summary>

Quando não há caminho Kerberos até o destino (acesso por IP, sem trust resolvível), a autenticação cai para NTLM, que precisa da senha ou do hash NT. (Capítulos [4](../como-o-ad-funciona/credenciais-e-sessoes-de-logon.md) e [17](../o-metodo-do-atacante/atravessando-fronteiras.md))

</details>

<details>

<summary>24. Que segredos de um domínio não têm mecanismo de troca?</summary>

A chave de backup DPAPI e a KDS root key. (Capítulo [18](../o-metodo-do-atacante/persistencia-e-dominancia.md))

</details>

<details>

<summary>25. Por que o Kerberoasting só é viável contra contas de usuário com SPN?</summary>

Porque o ticket é cifrado com a chave da conta de serviço, e só senhas escolhidas por pessoas são fracas o bastante para serem testadas offline. Contas de máquina e gMSAs têm senhas aleatórias longas. (Capítulo [5](../como-o-ad-funciona/kerberos.md))

</details>

<details>

<summary>26. O que um atacante ganha ao repassar uma autenticação NTLM, se não descobre a senha?</summary>

Uma sessão autenticada como a vítima no servidor alvo. Em um LDAP sem assinatura obrigatória, isso basta para alterar o diretório com os direitos dela. (Capítulo [4](../como-o-ad-funciona/credenciais-e-sessoes-de-logon.md))

</details>

<details>

<summary>27. Por que um servidor com delegação irrestrita é perigoso mesmo que nenhum administrador se conecte a ele?</summary>

Porque quem o administra pode coagir um Domain Controller a se autenticar nele, e o ticket recebido traz o TGT da conta do DC. (Capítulo [6](../como-o-ad-funciona/delegacao-kerberos.md))

</details>

<details>

<summary>28. Uma conta com delegação restrita para um serviço inofensivo de um DC é um risco?</summary>

Sim. O nome do serviço não fica na parte cifrada do ticket, então o ticket pode ser convertido em um ticket LDAP para o mesmo DC. (Capítulo [6](../como-o-ad-funciona/delegacao-kerberos.md))

</details>

<details>

<summary>29. Qual a diferença entre ESC1 e ESC3?</summary>

No ESC1 o solicitante informa o nome no próprio pedido. No ESC3 ele primeiro obtém um certificado de agente de registro e depois pede em nome de outra pessoa. (Capítulo [8](../como-o-ad-funciona/certificados.md))

</details>

<details>

<summary>30. Por que as regras padrão do AppLocker são fracas?</summary>

Porque permitem por caminho. Quem consegue gravar em uma pasta permitida executa o que quiser dali. (Capítulo [11](../as-defesas/o-que-as-defesas-enxergam.md))

</details>

<details>

<summary>31. Por que a conta DSRM sobrevive à troca de todas as senhas do domínio?</summary>

Porque é uma conta local do Domain Controller, guardada no SAM dele, fora do diretório. (Capítulo [18](../o-metodo-do-atacante/persistencia-e-dominancia.md))

</details>
