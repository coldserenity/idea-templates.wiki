# Insert Slf4J Logger
`private static final org.slf4j.Logger LOG = org.slf4j.LoggerFactory.getLogger($clazz$.class);`

$clazz$ = className()

# Log debug method start
`LOG.debug("In $methodName$($GROOVY_P_NAMES$)", $GROOVY_P_VALUES$);`

* $methodName$ = methodName()
* $GROOVY_P_NAMES$ = groovyScript("_1.collect { it + '={}' }.join(', ')",methodParameters())
* $GROOVY_P_VALUES$ = groovyScript("_1.collect { it }.join(', ')",methodParameters())

# Log debug method end
`LOG.debug("Out $methodName$(). Took {} ms", System.currentTimeMillis() - start);
* $methodName$ = methodName()