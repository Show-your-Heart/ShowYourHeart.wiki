## Introduction

In this section we will dive deep in the tecnhnical design of the review balance view of the `methods` app. 

This page is a *custom admin view*, therefore it is declared in the `views.py` file. It is also a `ListView` since we load all the available *open* `Survey`'s instances and provide a search bar with multiple filters.

Each row of the table is customized through the `survey_review_row` template and allows for multiple features that we will explore now.

## Edit a survey

Editing a survey inside a modal is a challenge for this stack since it requires front-end state management and partial template rendering. The approach that we have used is, embedding a variation of the existing `method_fill` template in a modal component. In order to do so the following process has to be managed:

### 1. Prepare a button to trigger the action

Lets look at the following code present in the `survey_review_row` template:

```html
<form 
    hx-get="{% url 'gov_admin:review_survey_actions' survey.id %}"
    hx-target="#modal-content"
    hx-disabled-elt="button"
    class="flex space-x-2 flex-nowrap justify-center"
>
    <c-button
        name="action"
        value="edit"
        type="submit"
        data-modal-target="edit-survey-modal"
        class="!p-0 bg-transparent flex justify-center hover:!bg-transparent border-none">
        <c-icon name="edit" class="text-blue-600"></c-icon>
    </c-button>
</form>
```

1. The button is wrapped in a form that will trigger an htmx request to the server
2. The target element of the request is set to the container modal of survey
3. The action that will be processed in the server is set through the value of the button field, in this case `edit`.

### 2. Handle the request

Now we need to first define the endpoint in the `admin.py` file:

```python
class SurveyAdmin(ModelAdmin):
    
    # [...]

    def get_urls(self):
        urls = [
            path(
                "review_survey_actions/<uuid:pk>/",
                self.admin_site.admin_view(
                    self.review_survey_action,
                ),
                name="review_survey_actions",
            ),
        ] + super().get_urls()
        return urls

```

Then add the logic:

```python
# @method_decorator(require_GET)
def review_survey_action(self, request, pk, **kwargs):
    if request.method == "GET":
        method_fill_context = prepare_method_fill_context(
            pk, None, None, None, None, request
        )
        survey = get_object_or_404(Survey, pk=pk)
        method_fill_context.update(
            {
                "survey_id": survey.id,
                "validate_survey": True
                if request.GET.get("action") == "info"
                else False,
            }
        )

        if request.GET.get("action") == "edit":
            # Display edit modal event
            headers = {
                "HX-Trigger": '{ "show-modal": { "id": "edit-survey-modal", '
                + '"titleDetails": " - '
                + survey.organization.vat_number
                + " "
                + survey.organization.name
                + '" } }',
            }

        # [...]
       
        return HttpResponse(
            render(
                request,
                "admin/methods/method_fill.html",
                method_fill_context,
            ),
            headers=headers,
        )

```

In this code we are doing three things:
     
1. Load data from DB 
2. Prepare a JS event `show-modal` with two parameters, that will open the container modal in the front-end
3. Render a template that will be add as a partial to the modal

### 3. React to the response

Now that the HTMX request has been responded the HTML has to react to it, in order to do so we have to define the container modal:

```HTML
<c-modals.base-modal 
    x-data="{ titleDetails: '' }" id="edit-survey-modal" 
    @show-modal.window="if($event.detail.id == 'edit-survey-modal'){ FlowbiteInstances.getAllInstances().Modal['edit-survey-modal'].show(); titleDetails = $event.detail.titleDetails; }" 
    @hide-modal.window="$event.detail.id == 'edit-survey-modal' ? FlowbiteInstances.getAllInstances().Modal['edit-survey-modal'].hide() : null"
    height="98vh"
>
    <c-slot name="title">
        <c-icon name="edit"></c-icon>
        <span class="font-bold"> {% trans "Edit balance" %}</span>
        <span x-text="titleDetails"></span>
    </c-slot>
</c-modals.base-modal>
```

In this code we can observe:

1. The matching id `edit-survey-modal` that was targeted by the HTMX request
2. The matching event handler `show-modal` that is trigger in a `window` scope


### 4. Manage front-end state

Since we make use of JS scripts, Flowbite and AlpineJS to add interactivity to the app we need to properly manage the state of the front-end on template load. 

The balance-review view is used to manage several surveys without reload, therefore we need to make sure that all variables and html partials are properly cleared and initilized.

The following fragment of code allows us to load JS scripts only once on page load, at the `suvery_review` template:

```html
  <c-slot name="extra_js">
    <script src="{% static 'js/field.js' %}"></script>
    <script src="{% static 'js/surveyStore.js' %}"></script>
    <script src="{% static 'js/indicatorsStore.js' %}"></script>
  </c-slot>
```

First lines of code you might have already noticed is Flowbites instances management:

```HTML
<c-modals.base-modal 
    x-data="{ titleDetails: '' }" id="edit-survey-modal" 
    @show-modal.window="if($event.detail.id == 'edit-survey-modal'){ FlowbiteInstances.getAllInstances().Modal['edit-survey-modal'].show(); titleDetails = $event.detail.titleDetails; }" 
```

Here we need to manually trigger the `Modal.show` method on the event handler to programatically show the modal once we get a response from the server.