http and https allowed:

`$wwwroot01='https://aulavirtual2.educa.madrid.org';`
`$wwwroot02='http://aulavirtual2.educa.madrid.org';`

`$search = array($wwwroot01.'/file.php/'.$mypreferences->backup_course,`

`$wwwroot01.'/file.php?file=/'.$mypreferences->backup_course,`
`$wwwroot01.'/file.php?file=%2f'.$mypreferences->backup_course,`
`$wwwroot01.'/file.php?file=%2F'.$mypreferences->backup_course,`
`$wwwroot02.'/file.php/'.$mypreferences->backup_course,`
`$wwwroot02.'/file.php?file=/'.$mypreferences->backup_course,`
`$wwwroot02.'/file.php?file=%2f'.$mypreferences->backup_course,`
`$wwwroot02.'/file.php?file=%2F'.$mypreferences->backup_course);`

`$replace = array('$@filephp@$', '$@filephp@$', '$@filephp@$', '$@filephp@$', '$@filephp@$', '$@filephp@$', '$@filephp@$', '$@filephp@$');`

`$result = str_replace($search,$replace,$content);`