# **Status de Serviço**

Função para consultar o Status de Serviço Da Sefaz:

	try {
			// Inicia As Configurações
//			ConfiguracoesIniciaisCte config = PrincipalTeste.iniciaConfigurações();
			
			br.inf.portalfiscal.cte.schema_200.consStatServCTe.TConsStatServ consStatServ = new br.inf.portalfiscal.cte.schema_200.consStatServCTe.TConsStatServ();
			consStatServ.setTpAmb(config.getAmbiente());
			consStatServ.setVersao(config.getVersaoCte());
			consStatServ.setXServ("STATUS");
			
			br.inf.portalfiscal.cte.schema_200.retConsStatServCTe.TRetConsStatServ retorno = Cte.statusServico(consStatServ , true );
			System.out.println("Status:" + retorno.getCStat());
			System.out.println("Motivo:" + retorno.getXMotivo());
			System.out.println("Data:" + retorno.getDhRecbto());
			
		} catch (CteException e) {
			System.out.println("Erro:" + e.getMessage());
		}