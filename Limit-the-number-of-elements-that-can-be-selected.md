This example show how two multiselect widgets can affect the selection of the other one.

See a working demo [here](http://mind2soft.com/labs/jquery/multiselect/selectRestrictions.html) :


    // this will elliminate use of unnecessary IF blokcs
    var dependantSelect = {
       'multiselect_primary': 'multiselect_secondary',
       'multiselect_secondary': 'multiselect_primary',
    };
    $('#multiselect_primary,#multiselect_secondary').multiselect(defaultOptions)
       .bind('multiselectChange', function(evt, ui) {
          var values = $.map(ui.optionElements, function(opt) { return $(opt).attr('value'); });

          var hideSelected = true;  // true = remove, false = disable
          var dependantElement = $("#" + dependantSelect[$(this).prop("id")]);
          // iterate through all unselected options in the dependant SELECT element
          dependantElement.find("option:not(:selected)").each(function() {
             // if the current option is one of the (de)selected dependant option, process it
             if ($.inArray(this.value, values) >= 0) {
                if (hideSelected) {
                   // this is a little tricky... and advanced as we dig inside the widget's private API.
                   // But we need to get the corresponding option's list element in the dependant multiselect
                   //
                   //  1. dependantElement.data("uix-multiselect")         get the widget's internal object
                   //  2.    .optionCache._elements                        get the option element's list cache
                   //  3.       [$(this).data("element-index")]            get the current OPTION element's internal cache index
                   //  4.    .listElement                                  get the actual list element in the widget
                   //  5.       [ui.selected ? "hide" : "show"]()          invoke "show" or "hide" depending if the dependant option is selected or not
                   dependantElement.data("uix-multiselect").optionCache._elements[$(this).data("element-index")].listElement[ui.selected ? "hide" : "show"]();
                } else {  // disable
                   $(this).attr("disabled", ui.selected);
                }
             }
          }).end().multiselect("refresh");   // refresh dependant multiselect

       });