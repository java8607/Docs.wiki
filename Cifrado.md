## # import java.io.IOException;
## # import java.util.Scanner;

## # import javax.swing.JOptionPane;

## # public class Principal {


## # 	public static void main(String[] args) throws IOException {
## # 		String texto;
## # 		int codigo;
## # 		char opcion = 0;
## # 		try {
## # 		
## # 		while(true) {		
## # 				do {
## # 					texto = JOptionPane.showInputDialog("Introduce un texto: ");
## # 				} while (texto.isEmpty());
## # 				do {
## # 					codigo = Integer.parseInt(JOptionPane.showInputDialog("Introduce el código: "));
## # 				} while (codigo < 1);
## # 				do {
## # 					String opcionStr =  JOptionPane.showInputDialog("(C) cifrar o (D) descifrar?: ");
## # 					if(!opcionStr.isEmpty()) {
## # 						opcion = opcionStr.charAt(0);
## # 					}
## # 				} while (Character.toUpperCase(opcion) != 'C' && Character.toUpperCase(opcion) != 'D');
## # 				if (Character.toUpperCase(opcion) == 'C') {
## # 					JOptionPane.showMessageDialog(null,"Texto cifrado: " + cifradoCesar(texto, codigo));
## # 				} else {
## # 					JOptionPane.showMessageDialog(null,"Texto descifrado: " + descifradoCesar(texto, codigo));
## # 				}
## # 		}
## # 		}catch(Exception e) {
## # 			JOptionPane.showMessageDialog(null, "Se presento un error inesperado");
## # 		}
## # 	}

## # 	public static String cifradoCesar(String texto, int codigo) {
## # 		StringBuilder cifrado = new StringBuilder();
## # 		codigo = codigo % 26;
## # 		for (int i = 0; i < texto.length(); i++) {
## # 			if (texto.charAt(i) >= 'a' && texto.charAt(i) <= 'z') {
## # 				if ((texto.charAt(i) + codigo) > 'z') {
## # 					cifrado.append((char) (texto.charAt(i) + codigo - 26));
## # 				} else {
## # 					cifrado.append((char) (texto.charAt(i) + codigo));
## # 				}
## # 			} else if (texto.charAt(i) >= 'A' && texto.charAt(i) <= 'Z') {
## # 				if ((texto.charAt(i) + codigo) > 'Z') {
## # 					cifrado.append((char) (texto.charAt(i) + codigo - 26));
## # 				} else {
## # 					cifrado.append((char) (texto.charAt(i) + codigo));
## # 				}
## # 			}
## # 		}
## # 		return cifrado.toString();
## # 	}

## # 	public static String descifradoCesar(String texto, int codigo) {
## # 		StringBuilder cifrado = new StringBuilder();
## # 		codigo = codigo % 26;
## # 		for (int i = 0; i < texto.length(); i++) {
## # 			if (texto.charAt(i) >= 'a' && texto.charAt(i) <= 'z') {
## # 				if ((texto.charAt(i) - codigo) < 'a') {
## # 					cifrado.append((char) (texto.charAt(i) - codigo + 26));
## # 				} else {
## # 					cifrado.append((char) (texto.charAt(i) - codigo));
## # 				}
## # 			} else if (texto.charAt(i) >= 'A' && texto.charAt(i) <= 'Z') {
## # 				if ((texto.charAt(i) - codigo) < 'A') {
## # 					cifrado.append((char) (texto.charAt(i) - codigo + 26));
## # 				} else {
## # 					cifrado.append((char) (texto.charAt(i) - codigo));
## # 				}
## # 			}
## # 		}
## # 		return cifrado.toString();
## # 	}
## # }
