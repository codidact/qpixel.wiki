System tests are tests that mimic normal user behavior as close as possible. They load the full page in a browser, and then click buttons and fill in information on the page to check whether the system really works.

System tests can be defined just like any other test. There is a good official manual available for how to write these:
https://guides.rubyonrails.org/testing.html#system-testing

There are some very important helpers available through a gem (library) called capybara. Its documentation can be found at:
https://rubydoc.info/github/teamcapybara/capybara/master#the-dsl

FInally, we define a few helpers of our own for some actions. Their definitions can be found in `test/application_system_test_case.rb`. For example, `log_in`, `log_out` and `confirm_email`. Note that all of these may change the page you are looking at, since they need to visit different pages to perform their action.