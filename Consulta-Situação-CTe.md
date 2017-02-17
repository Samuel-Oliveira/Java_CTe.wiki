# **Situação Cte**
Função para consultar a Situação da Cte na Sefaz:

		try {
			// Inicia As Configurações
			ConfiguracoesIniciaisCte config =  iniciaConfigurações();

			br.inf.portalfiscal.cte.schema_200.consSitCTe.TConsSitCTe consSitCTe = new br.inf.portalfiscal.cte.schema_200.consSitCTe.TConsSitCTe();
			consSitCTe.setVersao(config.getVersaoCte());
			consSitCTe.setTpAmb(config.getAmbiente());
			consSitCTe.setXServ("CONSULTAR");
			consSitCTe.setChCTe(chave);

			br.inf.portalfiscal.cte.schema_200.retConsSitCTe.TRetConsSitCTe retorno = Cte.consultaXml(consSitCTe , false);
			System.out.println("Status:" + retorno.getCStat());
			System.out.println("Motivo:" + retorno.getXMotivo());
			System.out.println("Data:" + retorno.getProtCTe().getInfProt().getDhRecbto());

			// Transforma O ProtCte do Retorno em XML
			String xmlProtCte = XmlUtil.objectToXml(retorno.getProtCTe());
			System.out.println("ProtCte: " + xmlProtCte);
			
			//Pega a NOta Assinado e Adiciona o Protocolo. Transformando ela em ProcNfe.
			TEnviCTe enviCte = XmlUtil.xmlToObject(XmlUtil.leXml("d:/xml/NotaAssinada.xml"), TEnviCTe.class);
			System.out.println("Xml Final: " + XmlUtil.criaCteProc(enviCte, retorno.getProtCTe()));

		} catch (CteException | JAXBException e) {
			System.out.println("Erro:" + e.getMessage());
		}