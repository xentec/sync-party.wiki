#include <math.h>

#define RADSTAND 264  //mm 

int v1, v2 r1,r2;

double alpha;

v2 = v1* ( 1+ ((r2-r1)*sin(alpha)/RADSTAND));


Links Kurve: Master innen
Rechts Kurve: Slave innen
Motor Ansteuerung:0x10 full reverse
                  0x30 stop
                  0x90 full forward
Steering Driver:
1200000 max negative degrees
1800000 max positive degrees