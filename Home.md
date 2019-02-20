<?php
  require_once('inic/load.php');
  
  $keys = 'Osobnosti';
  if(!empty($_GET['kosmonaut']))
  {
    require_once('engine/seo_a.php');
  }else
  {
    require_once('engine/seo_narozeniny.php'); //POKUD NIKDO NEMÁ NAROZENIY PAK VYTVOŘÍ NÁHODNOU OTÁZKU PRO SELECT SEO
  }
  if(empty($h_text)) //KDYŽ NIKDO NEMÁ NAROZENINY PROBĚHNOU NAČTENÉ OTÁZKY (RANDOM) NEBO(RANDOM ZE ZADANÉHO PÍSMENE UŽIVATELEM)
  {
    require_once('engine/seo_query.php');
  }
  mysqli_free_result($result);
?>
<!DOCTYPE html>
<html lang="cs-cz">           
  <head>  
  <meta http-equiv="content-type" content="text/html; charset=utf-8">
  <meta name="robots" content="all">
  <meta name="description" content="Kosmonauté, astronauté teikonauté. Přehled lidí co si pod zadkem nechali zapálit pořádnou šlehu. <?php echo $descrip; ?>>
  <meta name="keywords" content="<?php echo $keys; ?>, vesmír, raketa, univerzum, dobyvatel, pionýr, explorer, průzkumník, loď, kosmos">
  <meta name="author" content="Vlado Matuška">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <link rel="stylesheet" href="css/style.css">
  <link rel="shortcut icon" href="ikon.ico">
  <title>Dobivatelé vesmíru <?php echo $titl; ?></title>
  </head>  
  <body>
  <?php
    require_once('body/header.php');  
    require_once('body/nav.php');
    
    
    echo '<main>';      
    if(empty($_GET['kosmonaut']) and empty($_GET['narozeny']))
    {
      echo $h_text;  //NAČTE SE ÚVODNÍ A NÁHODNÝ OBSAH (POKUD NĚKDO NEMÁ NAROZENINY, PAK SE NAČTE OSLAVENEC V ZÁKLADNÍM OBSAHU PO NAČTENÍ)
    }else
    {        
      if(empty($_GET['kosmonaut']))
      {
        require_once('engine/select_d.php'); //NAČTE OBSAH PO KLIKNUTÍ NA DATUMY
      }else
      {
        require_once('engine/select_a.php'); //NAČTE OBSAH PO KLIKNUTÍ NA INICIÁLU ABECEDY          
      }
    }    
    echo '</main>';
    
  require_once('body/footer.php');
  ?>
  </body>
</html>
    
