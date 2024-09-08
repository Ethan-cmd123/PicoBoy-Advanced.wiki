### Create Rok
`rok = Rok(x,y, minRadius=11,maxRadius=15, initvx=0.0, initvy=0.0, initva=0.0, vmax=3,screen=Splash)`

minRadius is the minimum radius of the rock

maxRadius is the maximum radius of the rock

initvx is the initial X velocity

initvy is initial Y velocity

initva is initial acceleration

vman is max velocity

### Smash Rok
`rok.smash(impact_vx, impact_vy, roks)`

impact_vx is the X direction the smashed rocks will scatter in

impact_vy is the Y direction the smashed rocks will scatter in

roks is the array of all roks

### Remove Rok
`rok.annihilated(roks)`

roks is the array of all roks