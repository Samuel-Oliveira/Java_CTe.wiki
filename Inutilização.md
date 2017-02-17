# **Inutilização**

Função para Inutilizar faixa de números da Cte:

		try {
			// Inicia As Configurações
			ConfiguracoesIniciaisCte config =  iniciaConfigurações();

			br.inf.portalfiscal.cte.schema_200.inutCTe.TInutCTe inutCTe = new br.inf.portalfiscal.cte.schema_200.inutCTe.TInutCTe();
			inutCTe.setVersao(config.getVersaoCte());

			br.inf.portalfiscal.cte.schema_200.inutCTe.TInutCTe.InfInut infInut = new br.inf.portalfiscal.cte.schema_200.inutCTe.TInutCTe.InfInut();
			infInut.setId(id);
			infInut.setTpAmb(config.getAmbiente());
			infInut.setXServ("INUTILIZAR");
			infInut.setCUF(config.getEstado().getCodigoIbge());
			infInut.setAno(Short.parseShort("17"));
			infInut.setCNPJ(cnpj);
			infInut.setMod("57");
			infInut.setSerie("1");
			infInut.setNCTIni(numeroInicial);
			infInut.setNCTFin(numeroFinal);

			infInut.setXJust("Teste na Inutilizacao da Cte");
			inutCTe.setInfInut(infInut);

			br.inf.portalfiscal.cte.schema_200.retInutCTe.TRetInutCTe retorno = Cte.inutilizacao(inutCTe,true);
			br.inf.portalfiscal.cte.schema_200.retInutCTe.TRetInutCTe.InfInut infRetorno = retorno.getInfInut();
			System.out.println("Status:" + infRetorno.getCStat());
			System.out.println("Motivo:" + infRetorno.getXMotivo());
			System.out.println("Data:" + infRetorno.getDhRecbto());

		} catch (CteException e) {
			System.out.println("Erro:" + e.getMessage());
		}
