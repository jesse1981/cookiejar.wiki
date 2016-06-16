Controllers that are to have a GUI, **extend** off the template [[Component Classes|component]].  From here, you can specify a view, and an optional template to house it in.  For example:

    class help extends template {
        public function index() {
            $this->setView('help','_help.php');
        }
    }

The **setView** is a function off the template class, and has two parameters:

* View Name: This will load the file **template.php** from the directory: */views/[veiw_name]/*
* Template file: This will load the filename specified from the *templates* directory (optional)

It is important to note that the view is loaded first. A great common practice is to use the template function **loadPartialView** which will take the contents of the given path to a variable.  This way, as part of your template, you can place the name of the variable in the HTML block where it is designated to go.  For example, your view *template.php* could look like:

    <?php
    $content = $this->loadPartialView('views/explorer/content.php');
    ?>

And your template could pop this content in to the right block:

    <div style="width: 100%">
        <div id="main-content">
            <?php echo $content; ?>
        </div>
    </div>