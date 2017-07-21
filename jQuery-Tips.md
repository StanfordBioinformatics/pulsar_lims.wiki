
1. [How to get the relative URL in your application](#how-to-get-the-relative-url-in-your-application)

### How to get the relative URL in your application
Use ```window.location.pathname```. I use this in my javascript files whenever I perform an AJAX request to an action routed on a member of a model, compared to the model collection as a whole. Since it's routed to a member of the model, the action needs to know what model record we're dealing with. By default, Rails will stick the record ID in the URL, i.e. http://localhost:3000/sequencing_requests/4. Here, we have a SequencingRequest record whose ID is 4. In jQuery, I could use this as my relative URL to specify the destination of the request:
```
destination = "/sequencing_requests/" + rec_id
```
where ```rec_id``` is a variable that stores the record ID (4 in this case). But how do we pass that information (value for the record ID) to jQuery? First, say that I have want to perform my AJAX request when a user clicks on a particular checkbox:
```
<%= check_box_tag "plate_show_barcodes", "1", checked, id: "plate_show_barcodes" %><span> Show Barcodes</span>
```
I can set some custom data attributes (see https://www.w3schools.com/tags/att_global_data.asp) on this input element, i.e. 
```
<%= check_box_tag "plate_show_barcodes", "1", checked, id: "plate_show_barcodes", data: {plate_id: @plate.id} %><span> Show Barcodes</span>
```

In jQuery, I can then access such data attributes as follows:

```
$checkbox = $("#plate_show_barcodes")
alert($checkbox.data("plate-id"))
```

An alternative, perhaps simpler way, to attaching data properties to HTML elements is to reference the relative URL in the application that the user's browser is already visiting. 
```
get_path = window.location.pathname + "/sequencing_results/get_barcode_selector"
$.get get_path, $library_input.serialize(), (responseText,status,jqXHR) ->
``` 