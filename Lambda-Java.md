/** Recorrer Map **/

            Map<String, Object> map = comp.getAttributes();
            map.forEach((k, v) -> System.out.println("Key: " + k + ": Value: " + v));