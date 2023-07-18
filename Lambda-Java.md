## Loop Map

            Map<String, Object> map = comp.getAttributes();
            map.forEach((k, v) -> System.out.println("Key: " + k + ": Value: " + v));

## Filter list

		List<Clase> subLista1 =
				listaPrincipal.stream()
		         .filter(clase-> clase.getVariable().equals("1"))
		         .collect(Collectors.toList());
		
		List<Clase> subLista2 =
				listaPrincipal.stream()
		         .filter(clase-> !clase.getVariable().equals("1"))
		         .collect(Collectors.toList());		
		