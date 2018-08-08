Dicas de Código

<f:event type="preRenderView" listener="#{loginBean.testarSessaoLogada(controleSessaoBean)}" />

  <style>
    #formSalvarProduto input{width: 100%};
  </style>


    public void sincronizarProdutoPreco(List<ProdutoPreco> paramProdutoPreco, Conta conta) {
        if (!paramProdutoPreco.isEmpty()) {
            PrecoCTR precoCTR = new PrecoCTR();
            List<Preco> precos = precoCTR.listarPrecoCodigointeno(conta.getContaid());

            ProdutoCTR produtoCTR = new ProdutoCTR();
            List<Produto> produtos = produtoCTR.listar(conta.getContaid(), "codigointerno", true);
            //Alrera o codigo do cliente interno para o codigo clienteid;           

            Comparator<ProdutoPreco> cprodpreco = new Comparator<ProdutoPreco>() {
                @Override
                public int compare(ProdutoPreco c1, ProdutoPreco c2) {
                    return c1.getPrecoid().compareTo(c2.getPrecoid());
                }
            };

            Comparator<ProdutoPreco> cprodutoidt = new Comparator<ProdutoPreco>() {
                @Override
                public int compare(ProdutoPreco c1, ProdutoPreco c2) {
                    return c1.getProdutoid().compareTo(c2.getProdutoid());
                }
            };

            Comparator<ProdutoPreco> cprodprecocodint = new Comparator<ProdutoPreco>() {
                @Override
                public int compare(ProdutoPreco c1, ProdutoPreco c2) {
                    if (c1.getPrecoid().intValue() == (c2.getPrecoid().intValue())) {
                        return c1.getProdutoid().compareTo(c2.getProdutoid());
                    }
                    return c1.getPrecoid().compareTo(c2.getPrecoid());
                }
            };

            Collections.sort(paramProdutoPreco, cprodpreco);

            int x1, x2;

            x1 = 0;
            x2 = 0;
            while (precos.size() > x1 && paramProdutoPreco.size() > x2) {
                if (precos.get(x1).getCodigointerno().intValue() == paramProdutoPreco.get(x2).getPrecoid().intValue()) {
                    paramProdutoPreco.get(x2).setPrecoid(precos.get(x1).getPrecoid());
                    x2++;
                } else if (precos.get(x1).getCodigointerno().intValue() > paramProdutoPreco.get(x2).getPrecoid().intValue()) {
                    x2++;
                } else if (precos.get(x1).getCodigointerno().intValue() < paramProdutoPreco.get(x2).getPrecoid().intValue()) {
                    x1++;
                }
            }

            Collections.sort(paramProdutoPreco, cprodutoidt);

            x1 = 0;
            x2 = 0;
            while (produtos.size() > x1 && paramProdutoPreco.size() > x2) {
                if (produtos.get(x1).getCodigointerno().intValue() == paramProdutoPreco.get(x2).getProdutoid().intValue()) {
                    paramProdutoPreco.get(x2).setProdutoid(produtos.get(x1).getProdutoid());
                    x2++;
                } else if (produtos.get(x1).getCodigointerno().intValue() > paramProdutoPreco.get(x2).getProdutoid().intValue()) {
                    x2++;
                } else if (produtos.get(x1).getCodigointerno().intValue() < paramProdutoPreco.get(x2).getProdutoid().intValue()) {
                    x1++;
                }
            }

            ProdutoPrecoCTR produtoPrecoCTR = new ProdutoPrecoCTR();
            List<ProdutoPreco> listProdutoPrecoDiferente = new ArrayList<>();
            List<ProdutoPreco> listProdutoPresoConta = produtoPrecoCTR.listarProdutoPrecoCodigointeno(conta.getContaid());

            Collections.sort(paramProdutoPreco, cprodprecocodint);
            Collections.sort(listProdutoPresoConta, cprodprecocodint);

            FuncoesUtils.compararProdutoPrecos(paramProdutoPreco, listProdutoPresoConta, 0, 0, listProdutoPrecoDiferente);

            if (!listProdutoPrecoDiferente.isEmpty()) {
                for (ProdutoPreco p : listProdutoPrecoDiferente) {
                    p.setContaid(conta.getContaid());
                    if (!p.getExcluido()) {
                        produtoPrecoCTR.salvar(p);
                    } else {
                        produtoPrecoCTR.excluir(p);
                    }
                }
            }
        }
    }