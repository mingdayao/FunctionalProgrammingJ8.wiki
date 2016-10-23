Welcome to the FunctionalProgrammingJ8 wiki!
String methodName = "getFee";
		Method method = FEEService.class.getMethod(methodName, int.class, double.class, Holder.class);
		FEEService service = FEEService.class.newInstance();
		List<?> listData = new ArrayList<>();
		Holder<List<?>> holder1 = new Holder<List<?>>(listData);
		Class feeClazz = Fee.class;
		method.invoke(service, 1, 1.0, holder1);
		
		listData.forEach(data -> {
			System.out.println(data);
		});
		