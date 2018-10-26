Welcome to the Appom wiki where you'll find lots of additional information about Appom. You can find Appom list functions and some note about `Appium`.

# Race conditions and implicit waits
To use our example of finding elements: our code usually implicitly assumes that the element will be present before we try to find it. So that to make sure we can find elements successfully we always specify waiting time.
Example:
```ruby
# We have to sleep fixed timeout to make sure the screen is displayed
sleep 3 
# Call function email to get element from Appium server first
email = @driver.find_element(:accessibility_id, 'email_text_field')
# After getting element we can take action
email.send_keys('duchoang.vp@gmail.com')
```
Because the designers of Selenium were well aware of the element finding race conditions, a long time ago they added the ability in the Selenium (and we copied it with the Appium) server for the client to set an "implicit wait timeout". To resolve that problem we can find element with implicit waits
```ruby
# Declare a wait instance
wait = Selenium::WebDriver::Wait.new(timeout: 20)
# Wait will try get element before timeout.
email = wait.until { @driver.find_element(:accessibility_id, 'email_text_field') }
email.send_keys('duchoang.vp@gmail.com')
```
_With implicit waits we avoid specifying waiting time._

## Implicit waits in Appom
To avoid depend on Selenium we implemented Wait class ourselves.

Default Appom implicit wait time is 20 seconds. But we can configure by

```ruby
Appom.configure do |config|
  config.max_wait_time = 30
end
```

### Element
We apply implicit waits for `element` to help us can use element directly like
```ruby
login_page = LoginPage.new
login_page.email.send_keys('duchoang.vp@gmail.com')
```
 
### has_#{element_name}?
That function allow we can wait and check an element exist on screen
An element is considered to exist when we get at least one element from Appium reponse

### has_no_#{element_name}?
That function allow we can wait and check an element don't exist on screen
An element is considered to be non-existent when we can't get at least one element from Appium reponse

### get_all_#{element_name}
There is a special point of `find_elements` Appom function is:
Response from Appium when call that function always return with status 200. If the elements are looked for does not appear we will get empty array. This is not good in case we want to get the elements that we need.
`get_all_#{element_name}` function will try to get all elements util not get empty array
