# **Configurações CTe**

Para executar qualquer função CTe, deve-se inicializar as Configuração.

## Certificado Digital do Repositorio Do Windows A1 e A3:

              public static ConfiguracoesIniciaisCte iniciaConfigurações() throws CteException {
		// Certificado Windows
		Certificado certificado = CertificadoUtil.listaCertificadosWindows().get(0);
			
		return ConfiguracoesIniciaisCte.iniciaConfiguracoes(Estados.GO, ConstantesUtil.AMBIENTE.HOMOLOGACAO,
				certificado, "C:\\Cte\\Schemas_200", ConstantesUtil.VERSAO.V2_00);
	}

## Certificado Digital por Arquivo .pfx

	public static ConfiguracoesIniciaisCte iniciaConfigurações() throws CteException {
		// Certificado Arquivo, Parametros: -Caminho Certificado, - Senha
		Certificado certificado = CertificadoUtil.certificadoPfx("c:/certificado/certificado.pfx", "123456");

		return ConfiguracoesIniciaisCte.iniciaConfiguracoes(Estados.GO, ConstantesUtil.AMBIENTE.HOMOLOGACAO,
				certificado, "C:\\Cte\\Schemas_200", ConstantesUtil.VERSAO.V2_00);
	}


### Para Iniciar as Configurações utilize os Parametros:
- UF  (Estados.GO)
- Ambiente (ConstantesUtil.AMBIENTE.PRODUCAO - Produção, ConstantesUtil.AMBIENTE.HOMOLOGACAO - Homologação) 
- Certificado
- Caminho da pasta que se encontra os Schemas Xsd
- Versão da CTE.