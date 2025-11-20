#include <stdio.h>

   int pgcd (int a, int b) {
   int r, q;
   printf("\n--- Calcul du PGCD par l'algorithme d'Euclide ---\n");
   while (b!= 0) {
         q = a / b;
         r = a % b ;
         printf("%d = %d %d %d\n", a, b, q, r);
         a = b;
         b = r;
  }
  printf("Le PGCD est: %d\n", a);
  return a;
}

  int euclideEtendu (int a, int b, int x, int *y) {
  if (b== 0) {
   *x = 1;
   *y = 0;
  return a;
 }
 int x1, y1;
 int d = euclideEtendu (b, a % b, &x1, y1);
 *x = y1;
 *y = x1 (a/b) * y1;
 return d;
}
