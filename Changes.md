ReceiveFeedsMeta sample code 05/06/2020


            var rbService = new RabbitMQService();
            var conn = rbService.GetRabbitMQConnection();
            var feed = conn.CreateModel();

            feed.ExchangeDeclare("MetasV2", durable: true, type: ExchangeType.Fanout);
            var queName = feed.QueueDeclare().QueueName;
            feed.QueueBind(queName, "MetasV2", "");
            feed.BasicQos(0, 1, false);
            var consumer = new EventingBasicConsumer(feed);
            feed.BasicConsume(queName, false, consumer);
            SerilogHelper.Information($"Connected MetasV2 {queName}");

            consumer.Received += (model, ea) =>
            {
                var data = new ReceiveFeedv2() {Data = Encoding.UTF8.GetString(ea.Body), RouteKey = ea.RoutingKey,MessageType = ea.RoutingKey.Split('.').Skip(3).FirstOrDefault()};
                SerilogHelper.Information(data.RouteKey,data.MessageType);

                feed.BasicAck(ea.DeliveryTag, false);
            };
