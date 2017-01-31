#MvcPages

MvcPages is an abstraction layer on selenium driver that provides strongly typed helpers to interact with pages created with ASP.NET MVC framework. In ASP.NET MVC every form is connected with given ViewModel (or DTO, nomenclature doesn't matter). To get hight level of maintanance of views, strongly typed helpers should be used to render forms (**Html.EditorFor**, **Html.InputTextFor** etc). It's also a good practice to assign each form a unique id. It's eassiest then to create contextual styles and scripts as also spots all places related to given form.

The idea behind MvcPages is to used the same set of good practices from creating mantainable forms to create maintainable UI tests.