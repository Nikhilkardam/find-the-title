# find-the-title
this is to find the title pdf the opened browser


from selenium import webdriver
driver= webdriver.Chrome()
driver.get("https://google.com")
title = driver.title
print(title)
driver.quit()
