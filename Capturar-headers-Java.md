        String usuario = System.getProperty("user.name");
        HttpServletRequest request = (HttpServletRequest) 
        FacesContext.getCurrentInstance().getExternalContext().getRequest();
        String usuarioR = request.getRemoteUser();
        InetAddress localHost=null;
        try {
            localHost = InetAddress.getLocalHost();
        } catch (UnknownHostException e) {
        }
        String ip = request.getRemoteAddr();
        String host = request.getRemoteHost();
        System.out.println("Ip remota :"+ip);
        System.out.println("Host Remoto : "+host);
        System.out.println("Usuario Remoto: "+usuarioR);
        System.out.println("Ip local: "+localHost.getHostAddress());
        System.out.println("Host Local: "+localHost.getHostName());