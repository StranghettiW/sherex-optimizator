# Publicacao de atualizacoes

Este repositorio recebe as Releases do Sherex Optimizator. O aplicativo consulta este endereco sem token ou senha embutidos:

https://github.com/StranghettiW/sherex-optimizator

## Primeira instalacao

As copias antigas nao possuem atualizador. Cada pessoa precisa instalar manualmente a primeira versao com Velopack uma vez.

O instalador inicial ainda nao foi publicado. A integracao de desenvolvimento esta desabilitada enquanto o alerta anterior do Defender e o fluxo de instalacao/atualizacao nao forem verificados. Nao orientar a desativar o antivirus ou permitir arquivos detectados.

## Preparacao local

1. Instalar o SDK .NET 8 ou mais recente na maquina de desenvolvimento.
2. Instalar a CLI da mesma versao da biblioteca: `dotnet tool install --tool-path app/tools/velopack-cli vpk --version 1.2.161`.
3. Depois da revisao do arquivo e liberacao da distribuicao, configurar `app/configure-updates.ps1 -RepositoryUrl https://github.com/StranghettiW/sherex-optimizator -Enable`.
4. Executar `app/prepare-update-release.ps1 -Version 1.1.0` no projeto local. O script impede gerar arquivos enquanto a distribuicao estiver suspensa.
5. Conferir assinatura de codigo e testar instalacao e atualizacao entre duas versoes, incluindo o pedido de administrador. Nao publicar as pastas de desenvolvimento nem dados pessoais.

## Preparar uma Release no GitHub

1. Abrir **Actions > Preparar versao do Sherex > Run workflow**.
2. Informar uma versao crescente com tres numeros, por exemplo `1.1.0` ou `1.1.1`.
3. O workflow cria somente um rascunho, sem enviar atualizacoes aos computadores.
4. Anexar ao rascunho os arquivos gerados pelo Velopack, incluindo instalador, pacote completo e `releases.win.json`. Eles devem pertencer a mesma compilacao e canal `win`.
5. Trocar as notas do rascunho pelas alteracoes reais. Publicar como release estavel somente depois dos testes.

Nao editar o indice do Velopack manualmente. Rascunhos, prereleases e arquivos de codigo-fonte gerados automaticamente pelo GitHub nao substituem os pacotes do atualizador.

## Comportamento no computador

O cliente instalado verifica a primeira vez apos carregar e depois a cada seis horas. Se houver otimizacao em andamento, adia a verificacao. Baixa a nova versao em segundo plano e aplica depois de um fechamento normal; minimizar para a bandeja nao fecha o aplicativo.

O botao **Verificar atualizacoes** fica em **Meu perfil**. Builds de desenvolvimento e simulacoes nao instalam atualizacoes. O codigo de atualizacao nao apaga foto, nome nem backups armazenados fora da pasta versionada.

Referencias: [integracao](https://docs.velopack.io/integrating/overview), [GitHub como origem](https://docs.velopack.io/integrating/update-sources), [empacotamento](https://docs.velopack.io/packaging/overview).
