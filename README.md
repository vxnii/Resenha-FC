# Resenha FC

Jogo de futebol em navegador, em desenvolvimento.

## Como executar

Abra o arquivo `Resenha_FC_v3.html` em um navegador moderno (Chrome, Edge ou Firefox). Não é necessário instalar Unity, Node.js ou outro ambiente.

## Salvamento

O progresso é armazenado localmente no navegador (`localStorage`). Limpar os dados do navegador pode apagar o save. O progresso não é sincronizado entre dispositivos.

## Dados e avaliações

As informações de jogadores e clubes foram reunidas a partir de fontes públicas de futebol, incluindo Transfermarkt, FotMob, SofaScore, Liga Portugal e registros oficiais de clubes, com consultas em períodos diferentes de novembro e dezembro de 2026. ESPN e FotMob também foram usados como fontes complementares.

Os overalls são estimativas próprias do projeto, não avaliações oficiais das fontes. Alguns jogadores europeus foram estimados considerando fatores como valor de mercado e idade.

## Aviso

Projeto independente, em desenvolvimento, sem afiliação ou endosso das fontes citadas.

## Banco de jogadores e autenticidade

- **Elencos principais:** o cadastro foi montado com jogadores reais identificados em plantéis e fontes públicas. O código remove os registros marcados como fictícios da base principal.
- **Jogadores fictícios no banco inicial:** 0 registros marcados como fictícios são mantidos no elenco principal após a limpeza do cadastro.
- **Categorias de base:** alguns atletas jovens podem ser criados pelo próprio jogo durante a carreira; esses jogadores gerados não representam necessariamente pessoas reais.
- **Quantidade total de jogadores reais:** não é apresentada como um número fixo neste README, porque o banco reúne várias ligas e clubes, pode conter atualizações e o total disponível pode variar conforme a versão do jogo e o estado da carreira.
- **Limitações:** ter o nome de um atleta real não garante que todos os dados estejam perfeitamente atualizados. Elencos, clubes, idades e posições podem mudar ao longo da temporada; alguns clubes também têm plantéis incompletos.

## Como os dados são tratados

Os jogadores reais são cadastrados a partir de listas de elencos e fontes públicas. Os overalls e potenciais são estimativas próprias do Resenha FC, não notas oficiais. O jogo também pode ajustar atributos e posições para equilibrar a experiência de carreira.
