pkg_check_modules(CMOCKA REQUIRED cmocka>=2.0.3)

include(add_cmocka_test)

add_cmocka_test(config)
add_cmocka_test(common)
