How the app works

## Searching in the admin view caveats

When using the search bar in the admin views there are some important caveats. The current language used in the UI will be used as a filter for searching fields. For example, if we are searching for a method while using Spanish as our configured language, only the Spanish translations of the method's names will be used. The main obstacle here is that if there is no Spanish translation for a method it won't show up in search results while the item will be displayed in the list view with its English translation.

## Import functionality

### Translatable fields import

When importing data from csv files, remember to fill at least one of the columns related to a specific language in translatable fields. For exmpla if you are importing an Indicator one of the following columns must be filled: `name_en`, `name_nl`, `name_es`, `name_ca`, `name_eu`, `name_gl`, `name_fr` while the column `name` could be blank.

### Translatable related fields import

When importing an instance of a model with related fields, if the relation field is translatable the current user language will be used to find the matching instance. Therefore, make sure a translation to your current language is available and it matches the value specified in the dataset. As an example, if you are importing an indicator with Spanish selected as the current language the `topic_names` column must contain Spanish translations matching existing Spanish names in the topics that you want to link to the indicator, otherwise an `ObjectDoesNotExist` error will be raised. 