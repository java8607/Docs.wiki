=== Renderizado Componentes ===

       FacesContext context =  FacesContext.getCurrentInstance();
        UIViewRoot viewRoot =  context.getViewRoot();
        List<UIComponent> complist=null;
        complist =IteratorUtils.toList(viewRoot.getFacetsAndChildren());        
        recorrerComponentes(complist);        

            /**
             * Recorrer componentes del FacesContext
             * @param complist
             */
            public void recorrerComponentes(List<UIComponent> componentes) {
               List<UIComponent> subcomplist = null;
               for (UIComponent componente : componentes) {
                   System.out.println(componente.getId());
                   if (componente != null) {
                      if (componente.getId() != null && componente.getId().equalsIgnoreCase("ptnAuditarAuditoria")) {
                         componente.setRendered(false);
                         refrescarComponente(componente);
                     }
                     if (componente.getFacetsAndChildren() != null) {
                        subcomplist = IteratorUtils.toList(componente.getFacetsAndChildren());
                        recorrerComponentes(subcomplist);
                     }
                   }
               }
             }
        
         /**
          * Refrescar componente del FacesContext
          * @param componente
          */
           public void refrescarComponente(UIComponent componente) {
              if (componente != null) {
                  FacesContext.getCurrentInstance().getPartialViewContext().getRenderIds().add(componente.getClientId());
              }
           }