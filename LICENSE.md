public class AllDataTypesExample {
 public static void main(String[] args) {
 byte b = 100;
 short s = 10000;
 int i = 100000;
 long l = 1000000000L;
 float f = 10.5f;double d = 99.99;
 char c = 'A';
 boolean bool = true;
 String str = "Java Programming";
 int[] arr = {10, 20, 30, 40};
 System.out.println("BYTE: " + b);
 System.out.println("SHORT: " + s);
 System.out.println("INT: " + i);
 System.out.println("LONG: " + l);
 System.out.println("FLOAT: " + f);
 System.out.println("DOUBLE: " + d);
 System.out.println("CHAR: " + c);
 System.out.println("BOOLEAN: " + bool);
 System.out.println("STRING: " + str);
 System.out.print("ARRAY: ");
 for (int num : arr) {
 System.out.print(num + " ");
 }
 }
}
