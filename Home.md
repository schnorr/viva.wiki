Viva is an open-source tool used to analyze traces (in the [Paje File
Format](http://paje.sourceforge.net/download/publication/lang-paje.pdf))
registered during the execution of parallel or distributed
applications.  The tool is released under the [GNU General Public
Licence 3](http://www.gnu.org/licenses/gpl.html).

### Getting started

* How to [[Install]] Viva (start here)

### Documentation

For [[viva]] and [[vv_treemap]], you can get some documentation on the man pages.

* [[viva]] (Interactive Graph Visualization)
* [[vv_treemap]] (Squarified Treemap Visualization)
* [Paje File Format](http://paje.sourceforge.net/download/publication/lang-paje.pdf) (Complete description of the Paje file format)

## External tools, tracers, et cetera

There is a [comprehensive list of available
tracers/converters](http://paje.sf.net/tracers.html) that generate
Paje trace files. The [old Paje website](http://paje.sf.net)
aggregates a bunch of information on the Paje approach, such as
publications and so on. If you have traces in
[Rastro](https://github.com/schnorr/akypuera/tree/master/librastro),
[TAU](http://www.cs.uoregon.edu/Research/tau/home.php),
[OTF2](http://score-p.org/), and
[OTF](http://www.tu-dresden.de/zih/otf/) trace file formats, keep in
mind that there is a converter [from each of these formats (using
Akypuera tools)](http://github.com/schnorr/akypuera) to Paje. If you
need to create your own Paje trace file generator, we strongly
encourage you to use [libpoti](http://github.com/schnorr/poti), since
all future evolutions of the Paje file format will be firstly
available through poti.
