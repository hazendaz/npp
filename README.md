Notepad++ Maven Distribution
----------------------------

[![Java CI](https://github.com/hazendaz/npp/actions/workflows/ci.yaml/badge.svg)](https://github.com/hazendaz/npp/actions/workflows/ci.yaml)
[![Maven Central](https://img.shields.io/maven-central/v/com.github.hazendaz.npp/npp?label=Maven%20Central)](https://central.sonatype.com/artifact/com.github.hazendaz.npp/npp)
[![GPL v3](https://img.shields.io/badge/license-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0.html)

![hazendaz](src/site/resources/images/hazendaz-banner.jpg)

This project republishes official Notepad++ distributions in a form consumable from Maven Central.

For information about Notepad++ itself, please see the upstream project [npp](https://github.com/notepad-plus-plus/notepad-plus-plus)

## Motivation

Notepad++ does not currently publish artifacts to Maven Central.  
This project exists to provide a Maven-friendly distribution for build systems and environments that rely on Maven repositories, without altering the upstream software.

This project is not affiliated with or endorsed by the Notepad++ project.

## License

This artifact redistributes Notepad++ under the GNU General Public License v3, without modification.  
The full license text is included in the `LICENSE` file.

## Deprecation

Due to sonatype cap limits, this is being deprecated.  These are available in github releases now and I do need to ask team to turn on immutability.
