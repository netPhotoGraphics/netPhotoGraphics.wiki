Believe it or not the long term bug count of software is directly impacted by code readability. For this reason I ask that contributors follow as much as possible the ZenPhoto20 coding style. I am using the NetBeansIDE 8.0 editor and find in general its default reformatting settings make for easily readable code. There are some exceptions to this (and even some things that it insists on that could be better.) At any rate, if I make a modification to some code it necessarily will get reformatted by NetBeans.

The area it does not do so well with is transitions between in-line HTML and PHP code such as the following:

`	<?php if ($option1) include ("inc-aux.php"); ?>
	<h1 id="tagline"><?php
		printParentBreadcrumb("", " / ", " / ");
		printAlbumBreadcrumb("", " / ");
		?><?php printImageTitle(true); ?></h1>
	<?php if ($zpfocus_logotype) { ?>
		<a style="display:block;" href="<?php echo getGalleryIndexURL(); ?>"><img src="<?php echo $_zp_themeroot; ?>/images/<?php echo $zpfocus_logofile; ?>" alt="<?php echo getBareGalleryTitle(); ?>" /></a>
	<?php } else { ?>
		<h2 id="logo"><a href="<?php echo getGalleryIndexURL(); ?>"><?php echo getBareGalleryTitle(); ?></a></h2>
	<?php } ?>`

I find the following much easier to read (and therefore to maintain)

`1	<?php if ($zpfocus_social) include ("inc-social.php"); ?>
2	<h1 id="tagline"><?php
3		printParentBreadcrumb("", " / ", " / ");
4		printAlbumBreadcrumb("", " / ");
5		?><?php printImageTitle(true); ?></h1>
6	<?php
7	if ($zpfocus_logotype) {
8		?>
9		<a style="display:block;" href="<?php echo getGalleryIndexURL(); ?>"><img src="<?php echo $_zp_themeroot; ?>/images/<?php echo $zpfocus_logofile; ?>" alt="<?php echo getBareGalleryTitle(); ?>" /></a>
10	        <?php
11	} else {
12	?>
		<h2 id="logo"><a href="<?php echo getGalleryIndexURL(); ?>"><?php echo getBareGalleryTitle(); ?></a></h2>
		<?php
	}
	?>`
