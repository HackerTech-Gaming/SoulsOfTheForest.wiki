Souls of the Forest uses the OS Games versioning standard (OSGVS from now on). Every time a new development stage is reached, the version numbers reset (i.e. alpha a0.3.0 is not the same as beta b0.3.0), a bit like Minecraft. Development releases during full release will use a different versioning system (outlined later)

# How it works
## OSGVS type 1
The system used in *almost* all versions
***
**X.Y.Z[a]**
***
X - Major release, 0 is development version [integer]

Y - Minor release, changes every time a small but significant change is introduced (i.e. new level) [integer]

Z - Major Patch number, changes generally when a major bug(s) is(/are) patched [integer]

a - Minor patch, changes every time a small collection of bugs is patched [lowercase letter]
***
### In [Pre-Alpha](Pre-Alpha-development-phase)
X - stays at 0

Y - stays at 0

Z - Milestone releases, changes when a new feature is added

a - Bug fixes for milestone releases
***
## OSGVS type 2
Intended for development versions between official releases (i.e. between v1.0.3 and v1.1.0)
***
**YYYY.MM.Xa**
***
YYYY - 4 digit year (i.e. 2020)

MM - 2 digit month (i.e. 09)

X - Version, changes every time a new version is reached or resets if the month changes

a - Revision, same as minor patch, always present