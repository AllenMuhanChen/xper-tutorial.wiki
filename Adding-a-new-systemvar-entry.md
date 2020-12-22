Adding a new systemvar entry is easy:
1. Add the systemvar manually in the database.
2. In your config write a new getter:

@Bean(scope = DefaultScopes.PROTOTYPE)
public Integer xperChoiceLength() {
	return Integer.parseInt(baseConfig.systemVariableContainer().get("xper_choice_length", 0));
}