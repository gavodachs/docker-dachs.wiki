# Growing an RD: SSA+form

 Below we exercise the creation of a resource on its steps, defining each block and verifying the partial results. 
 We start from the most basic block: the resource/schema metadata. Then define table and data contents. Finally, we define the services interface.

1. [Resource metadata](#resource-metadata)
1. Table definition
1. Data mapping
1. Services


 In this example we will setup an interface for spectral data access. Since a spectrum itself is a collection of _energy-vs-flux_ values, and we want to provide a set of such spectra, we can visualize such interface as a table of spectra, where each spectrum is stored in a file. Such file can be a FITS or VOtable format file. An example of such kind of table can be seen at the [MAGIC-VObs](http://vobs.magic.pic.es/fits/), where they relate observational data (in FITS format) to the corresponding articles.

 Infact, here we will use that data -- which is public -- to configure a [SSA service]() and a web/form interface. The files we need for the this example can be found [here]().

Obs: This tutorial is based on an email that Markus Demleitner sent me in response of a "simple,clean RD structure for SSA" help request I asked. I here try to expand and structure for the benefit of others like me.

Note-1: It is supposed that GAVO/DaCHS server is installed and running on your system. For more information on that please go to [the install guide](http://docs.g-vo.org/DaCHS/install.html).

Note-2: The terms "gavo" and "dachs" are used interchangeably here; if/whenever necessary to make distinction it will be emphasized.

 For simplicity, consider the commands herein to be executed from inside `/var/gavo/inputs/magic`, which is an empty directory (_i.e_, `magic`) so far, just created for this example.


## Resource metadata

 As explainded in ["the structure of an RD"](The-structure-of-an-RD), the set of `meta` elements at the beggining of your RD are there to explain why does it exist. To not start from a blank sheet, DaCHS provides a way to generate a template for such (meta)data collection. And it goes like described in [its guide](http://docs.g-vo.org/DaCHS/tutorial.html#starting-from-scratch):

```
$ gavo admin dumpDF src/template.rd_ > q.rd
```

, fulfilling the blank parts ("___") for our case we would have something like:

```
<resource schema="magic">
	<meta name="title">MAGIC.pic transformed</meta>
	<meta name="description">
		The [MAGIC](https://magic.mpp.mpg.de/) project observes the
		VHE sky (GeV~TeV) through Cherenkov radiation events.
		The project is operating since 2004 and with the support
		from the [SVO](http://svo.cab.inta-csic.es/main/index.php) team
		they provide data access through a [VO](http://vobs.magic.pic.es/) services.
		Our goal here is to provide the same kind of service with the difference
		that the data is transformed and homogeneized in its flux units to values
		in 'erg/(s.cm2)' and photon energy in equivalent 'Hz' frequency values.
	</meta>
	<meta name="creationDate">02-02-2016</meta>
	<meta name="subject">Spectra</meta>
	<meta name="subject">VHE sources</meta>
	<meta name="subject">Gamma-ray emission</meta>

	<meta name="creator.name">Discussion</meta>
	<meta name="contact.name">Discussion</meta>
	<meta name="contact.email">Discussion</meta>

	<meta name="instrument">MAGIC</meta>
	<meta name="facility">MAGIC</meta>

	<meta name="source">
		The MAGIC data center, http://magic.pic.es/
	</meta>
	<meta name="contentLevel">Research</meta>
	<meta name="type">Catalog</meta>  <!-- or Archive, Survey -->

	<meta name="coverage">
		<meta name="waveband">Gamma-ray</meta> <!-- One of Radio, Millimeter,
			Infrared, Optical, UV, EUV, X-ray, Gamma-ray, can be repeated -->
		<meta name="profile">AllSky ICRS</meta>
	</meta>

</resource>
```

 Having fulfilled such `meta` fields, we already have something to show. To see it, just give it to gavo:

```
$ gavo imp magic/q.rd
```

 Dachs should complain with a `warning` about the lack of `data element`, and we should see some of the `meta` data (`title` and `description` to be true) projected at the url `http://localhost:8080/browse/magic/q`.
 To understand better the metadata fields just provided and all the other options available in DaCHS, please take a look at [tut::More-on-metadata](http://docs.g-vo.org/DaCHS/tutorial.html#more-on-metadata) and [ref::RMI-style-metadata](http://docs.g-vo.org/DaCHS/ref.html#rmi-style-metadata).

 **dd**:[IVOA on Resources Metadata](http://docs.g-vo.org/DaCHS/ref.html#rmi-style-metadata)