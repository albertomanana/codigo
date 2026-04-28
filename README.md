-- MariaDB dump 10.19  Distrib 10.4.32-MariaDB, for Win64 (AMD64)
--
-- Host: localhost    Database: flacofitness
-- ------------------------------------------------------
-- Server version	10.4.32-MariaDB

/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;
/*!40103 SET @OLD_TIME_ZONE=@@TIME_ZONE */;
/*!40103 SET TIME_ZONE='+00:00' */;
/*!40014 SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0 */;
/*!40014 SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0 */;
/*!40101 SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='NO_AUTO_VALUE_ON_ZERO' */;
/*!40111 SET @OLD_SQL_NOTES=@@SQL_NOTES, SQL_NOTES=0 */;

--
-- Table structure for table `activity_log`
--

DROP TABLE IF EXISTS `activity_log`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `activity_log` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `action_key` varchar(80) NOT NULL,
  `actor_profile` varchar(40) NOT NULL,
  `browser_token` varchar(80) DEFAULT NULL,
  `description` varchar(255) NOT NULL,
  `entity_id` bigint(20) DEFAULT NULL,
  `entity_type` varchar(40) NOT NULL,
  `module_key` varchar(60) NOT NULL,
  `occurred_at` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `route` varchar(255) DEFAULT NULL,
  `title` varchar(180) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_activity_module` (`module_key`,`occurred_at`),
  KEY `idx_activity_entity` (`entity_type`,`entity_id`),
  KEY `idx_activity_browser_profile` (`browser_token`,`actor_profile`)
) ENGINE=InnoDB AUTO_INCREMENT=92 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `asistencias`
--

DROP TABLE IF EXISTS `asistencias`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `asistencias` (
  `fecha` date NOT NULL,
  `hora_entrada` time(6) DEFAULT NULL,
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `usuario_id` bigint(20) NOT NULL,
  `observaciones` varchar(500) DEFAULT NULL,
  `sesion_clase_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKccdawi1xauunxnelvy81jr57q` (`usuario_id`),
  KEY `FKbpupvgjwjfta071ggkygdk1df` (`sesion_clase_id`),
  CONSTRAINT `FKbpupvgjwjfta071ggkygdk1df` FOREIGN KEY (`sesion_clase_id`) REFERENCES `sesiones_clase` (`id`),
  CONSTRAINT `FKccdawi1xauunxnelvy81jr57q` FOREIGN KEY (`usuario_id`) REFERENCES `usuarios` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=21017 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `clases`
--

DROP TABLE IF EXISTS `clases`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `clases` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `activa` bit(1) NOT NULL,
  `capacidad_sugerida` int(11) NOT NULL,
  `descripcion` text DEFAULT NULL,
  `nombre` varchar(120) NOT NULL,
  `observaciones` text DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=11 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `gastos`
--

DROP TABLE IF EXISTS `gastos`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `gastos` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `activo` bit(1) NOT NULL,
  `concepto` varchar(160) NOT NULL,
  `estado` varchar(30) NOT NULL DEFAULT 'PENDIENTE',
  `fecha_gasto` date NOT NULL,
  `maquina_id` bigint(20) DEFAULT NULL,
  `material_id` bigint(20) DEFAULT NULL,
  `categoria` enum('AGUA','ALQUILER','IMPUESTOS','INTERNET','LIMPIEZA','LUZ','MANTENIMIENTO','MAQUINA','MARKETING','MATERIAL','NOMINA','OTROS','SOFTWARE') NOT NULL,
  `fecha_creacion` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `importe` decimal(10,2) NOT NULL,
  `observaciones` text DEFAULT NULL,
  `proveedor` varchar(120) DEFAULT NULL,
  `staff_responsable_id` bigint(20) DEFAULT NULL,
  `fecha_vencimiento` date DEFAULT NULL,
  `tipo_gasto` enum('FIJO','VARIABLE') NOT NULL,
  `gasto_recurrente_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_gastos_recurrente_vencimiento` (`gasto_recurrente_id`,`fecha_vencimiento`),
  KEY `FK9xnd4gh6c5gwp4u4tivuedaep` (`maquina_id`),
  KEY `FKqpuy8pwvwbvp89kawcnf6367n` (`material_id`),
  KEY `FKrkc025tunqljhjtjdjapnok4e` (`staff_responsable_id`),
  KEY `idx_gastos_fecha_vencimiento` (`fecha_vencimiento`),
  KEY `idx_gastos_estado` (`estado`),
  CONSTRAINT `FK1tv6uqjoii7bns024rmua5si1` FOREIGN KEY (`gasto_recurrente_id`) REFERENCES `gastos_recurrentes` (`id`),
  CONSTRAINT `FK9xnd4gh6c5gwp4u4tivuedaep` FOREIGN KEY (`maquina_id`) REFERENCES `maquinas` (`id`),
  CONSTRAINT `FKqpuy8pwvwbvp89kawcnf6367n` FOREIGN KEY (`material_id`) REFERENCES `materiales` (`id`),
  CONSTRAINT `FKrkc025tunqljhjtjdjapnok4e` FOREIGN KEY (`staff_responsable_id`) REFERENCES `staff_perfiles` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=12 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `gastos_recurrentes`
--

DROP TABLE IF EXISTS `gastos_recurrentes`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `gastos_recurrentes` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `activo` bit(1) NOT NULL,
  `categoria` enum('AGUA','ALQUILER','IMPUESTOS','INTERNET','LIMPIEZA','LUZ','MANTENIMIENTO','MAQUINA','MARKETING','MATERIAL','NOMINA','OTROS','SOFTWARE') NOT NULL,
  `concepto` varchar(160) NOT NULL,
  `fecha_creacion` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `fecha_inicio` date NOT NULL,
  `fecha_proximo_cargo` date NOT NULL,
  `frecuencia` enum('ANUAL','MENSUAL','QUINCENAL','SEMANAL','TRIMESTRAL') NOT NULL,
  `importe` decimal(10,2) NOT NULL,
  `observaciones` text DEFAULT NULL,
  `proveedor` varchar(120) DEFAULT NULL,
  `tipo_gasto` enum('FIJO','VARIABLE') NOT NULL,
  `maquina_id` bigint(20) DEFAULT NULL,
  `material_id` bigint(20) DEFAULT NULL,
  `staff_responsable_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKhune680r2pn4emyylj70xr1mu` (`maquina_id`),
  KEY `FKl3ew2frbin0blw1efn799r9hm` (`material_id`),
  KEY `FKi66jxxuta4wi4vj7r3r4ff0q7` (`staff_responsable_id`),
  CONSTRAINT `FKhune680r2pn4emyylj70xr1mu` FOREIGN KEY (`maquina_id`) REFERENCES `maquinas` (`id`),
  CONSTRAINT `FKi66jxxuta4wi4vj7r3r4ff0q7` FOREIGN KEY (`staff_responsable_id`) REFERENCES `staff_perfiles` (`id`),
  CONSTRAINT `FKl3ew2frbin0blw1efn799r9hm` FOREIGN KEY (`material_id`) REFERENCES `materiales` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `maquinas`
--

DROP TABLE IF EXISTS `maquinas`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `maquinas` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `activo` bit(1) NOT NULL,
  `descripcion` text DEFAULT NULL,
  `estado` enum('ACTIVA','AVERIADA','MANTENIMIENTO','OPERATIVA','RETIRADA') NOT NULL,
  `nombre` varchar(120) NOT NULL,
  `categoria` enum('CARDIO','FUERZA','FUNCIONAL','MOVILIDAD','OTROS') NOT NULL,
  `fecha_compra` date DEFAULT NULL,
  `fecha_creacion` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `foto_path` varchar(255) DEFAULT NULL,
  `marca` varchar(80) DEFAULT NULL,
  `modelo` varchar(80) DEFAULT NULL,
  `numero_serie` varchar(120) DEFAULT NULL,
  `observaciones` text DEFAULT NULL,
  `proxima_revision` date DEFAULT NULL,
  `ubicacion` varchar(140) DEFAULT NULL,
  `ultima_revision` date DEFAULT NULL,
  `coste_compra` decimal(10,2) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UK1fy737kutsbvx63tfvdtgk78a` (`numero_serie`)
) ENGINE=InnoDB AUTO_INCREMENT=7 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `materiales`
--

DROP TABLE IF EXISTS `materiales`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `materiales` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `activo` bit(1) NOT NULL,
  `descripcion` text DEFAULT NULL,
  `nombre` varchar(120) NOT NULL,
  `categoria` enum('CONSUMIBLE','ENTRENAMIENTO','LIMPIEZA','OFICINA','OTROS','SEGURIDAD') NOT NULL,
  `coste_unitario` decimal(10,2) DEFAULT NULL,
  `estado` enum('AGOTADO','BAJO_STOCK','DISPONIBLE','INACTIVO') NOT NULL,
  `fecha_creacion` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `observaciones` text DEFAULT NULL,
  `proveedor` varchar(120) DEFAULT NULL,
  `stock` int(11) NOT NULL,
  `stock_minimo` int(11) NOT NULL,
  `ubicacion` varchar(140) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `membresias`
--

DROP TABLE IF EXISTS `membresias`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `membresias` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `activo` bit(1) NOT NULL,
  `beneficios` text DEFAULT NULL,
  `descripcion` text DEFAULT NULL,
  `duracion_dias` int(11) NOT NULL,
  `nombre` varchar(120) NOT NULL,
  `precio_mensual` decimal(10,2) NOT NULL,
  `tipo_membresia` enum('ESTUDIANTE','MENSUAL','PREMIUM','PRUEBA','TRIMESTRAL') NOT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `membresias_usuario`
--

DROP TABLE IF EXISTS `membresias_usuario`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `membresias_usuario` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `estado` enum('ACTIVA','CANCELADA','CONGELADA','PENDIENTE','PRUEBA','VENCIDA') NOT NULL,
  `fecha_creacion` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `fecha_fin` date DEFAULT NULL,
  `fecha_inicio` date NOT NULL,
  `observaciones` text DEFAULT NULL,
  `origen` varchar(80) DEFAULT NULL,
  `precio_snapshot` decimal(10,2) NOT NULL,
  `plan_id` bigint(20) NOT NULL,
  `usuario_id` bigint(20) NOT NULL,
  PRIMARY KEY (`id`),
  KEY `FKnumck0qw85hic6aq87wu8kb35` (`plan_id`),
  KEY `FKg3uw7cp8i85cfptbgqekag3g4` (`usuario_id`),
  CONSTRAINT `FKg3uw7cp8i85cfptbgqekag3g4` FOREIGN KEY (`usuario_id`) REFERENCES `usuarios` (`id`),
  CONSTRAINT `FKnumck0qw85hic6aq87wu8kb35` FOREIGN KEY (`plan_id`) REFERENCES `planes` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=2080 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `nominas`
--

DROP TABLE IF EXISTS `nominas`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `nominas` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `bonus` decimal(10,2) NOT NULL,
  `deducciones` decimal(10,2) NOT NULL,
  `estado` enum('BORRADOR','CANCELADA','EMITIDA','PAGADA') NOT NULL,
  `fecha_creacion` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `fecha_emision` date NOT NULL,
  `periodo` varchar(7) NOT NULL,
  `referencia` varchar(80) NOT NULL,
  `salario_base` decimal(10,2) NOT NULL,
  `salario_neto` decimal(10,2) NOT NULL,
  `gasto_id` bigint(20) DEFAULT NULL,
  `staff_perfil_id` bigint(20) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_nomina_staff_periodo` (`staff_perfil_id`,`periodo`),
  UNIQUE KEY `UKt5jhjfvny0mi1a5h2icuuot15` (`referencia`),
  UNIQUE KEY `UKswpim9yo7wixrwrao9ig06qi0` (`gasto_id`),
  CONSTRAINT `FKh3l639itv1l7id4v43iwmn494` FOREIGN KEY (`gasto_id`) REFERENCES `gastos` (`id`),
  CONSTRAINT `FKtaf5rhjf4w03ek2akjfjlcf8i` FOREIGN KEY (`staff_perfil_id`) REFERENCES `staff_perfiles` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=5 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `pagos`
--

DROP TABLE IF EXISTS `pagos`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `pagos` (
  `fecha_pago` date DEFAULT NULL,
  `fecha_vencimiento` date NOT NULL,
  `monto` decimal(10,2) NOT NULL,
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `plan_id` bigint(20) DEFAULT NULL,
  `usuario_id` bigint(20) NOT NULL,
  `referencia` varchar(36) NOT NULL,
  `estado` enum('PAGADO','PENDIENTE','PROGRAMADO','VENCIDO') NOT NULL,
  `metodo_pago` enum('EFECTIVO','TARJETA','TRANSFERENCIA') NOT NULL,
  `membresia_usuario_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UKdavos0a2qshm9gu0c36rqpt8g` (`referencia`),
  KEY `FKsxl5xhgrm2ss18nm5yky13nnk` (`plan_id`),
  KEY `FKnv3skx0qnku57yljq0bu88oot` (`usuario_id`),
  KEY `FKhy4i3ofkl56tqfxltd8rl71i0` (`membresia_usuario_id`),
  CONSTRAINT `FKhy4i3ofkl56tqfxltd8rl71i0` FOREIGN KEY (`membresia_usuario_id`) REFERENCES `membresias_usuario` (`id`),
  CONSTRAINT `FKnv3skx0qnku57yljq0bu88oot` FOREIGN KEY (`usuario_id`) REFERENCES `usuarios` (`id`),
  CONSTRAINT `FKsxl5xhgrm2ss18nm5yky13nnk` FOREIGN KEY (`plan_id`) REFERENCES `planes` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=8837 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `planes`
--

DROP TABLE IF EXISTS `planes`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `planes` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `nombre` varchar(100) NOT NULL,
  `descripcion` text DEFAULT NULL,
  `precio_mensual` decimal(10,2) NOT NULL,
  `duracion_dias` int(11) NOT NULL DEFAULT 30,
  `activo` tinyint(1) DEFAULT 1,
  `beneficios` text DEFAULT NULL,
  `tipo_membresia` enum('ESTUDIANTE','MENSUAL','PREMIUM','PRUEBA','TRIMESTRAL') DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `recent_visit`
--

DROP TABLE IF EXISTS `recent_visit`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `recent_visit` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `access_profile` varchar(40) NOT NULL,
  `browser_token` varchar(80) NOT NULL,
  `entity_id` bigint(20) NOT NULL,
  `entity_type` varchar(40) NOT NULL,
  `icon_key` varchar(40) DEFAULT NULL,
  `title` varchar(180) NOT NULL,
  `url` varchar(255) NOT NULL,
  `visited_at` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  PRIMARY KEY (`id`),
  KEY `idx_recent_visit_browser_profile` (`browser_token`,`access_profile`),
  KEY `idx_recent_visit_visited_at` (`visited_at`)
) ENGINE=InnoDB AUTO_INCREMENT=38 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `reservas_sesion`
--

DROP TABLE IF EXISTS `reservas_sesion`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `reservas_sesion` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `fecha_reserva` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `sesion_id` bigint(20) NOT NULL,
  `usuario_id` bigint(20) NOT NULL,
  `estado` enum('ASISTIO','CANCELADA','NO_ASISTIO','RESERVADA') NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UKspn9afnefifwg84urnp59wyq5` (`sesion_id`,`usuario_id`),
  KEY `FKnpqgwuqmljvtyjvttsaspv9v3` (`usuario_id`),
  CONSTRAINT `FKkq5ernd0vciw2ckbrh7td2aog` FOREIGN KEY (`sesion_id`) REFERENCES `sesiones_clase` (`id`),
  CONSTRAINT `FKnpqgwuqmljvtyjvttsaspv9v3` FOREIGN KEY (`usuario_id`) REFERENCES `usuarios` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=89 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `roles`
--

DROP TABLE IF EXISTS `roles`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `roles` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `nombre` varchar(100) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `nombre` (`nombre`)
) ENGINE=InnoDB AUTO_INCREMENT=84 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `rutinas`
--

DROP TABLE IF EXISTS `rutinas`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `rutinas` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `nombre` varchar(120) NOT NULL,
  `descripcion` varchar(500) DEFAULT NULL,
  `fecha_creacion` timestamp NOT NULL DEFAULT current_timestamp(),
  `objetivo` enum('FUERZA','HIPERTROFIA','MANTENIMIENTO','PERDIDA_GRASA') NOT NULL,
  `activa` tinyint(1) DEFAULT 1,
  `tipo_rutina` enum('GENERAL','PERSONALIZADA') NOT NULL,
  `staff_responsable_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FK9hrafxqrqa9l0xryp2ggolxxt` (`staff_responsable_id`),
  CONSTRAINT `FK9hrafxqrqa9l0xryp2ggolxxt` FOREIGN KEY (`staff_responsable_id`) REFERENCES `staff_perfiles` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=37 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `sesiones_clase`
--

DROP TABLE IF EXISTS `sesiones_clase`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `sesiones_clase` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `aforo` int(11) NOT NULL,
  `estado` enum('CANCELADA','FINALIZADA','PROGRAMADA') NOT NULL,
  `fecha` date NOT NULL,
  `hora_fin` time(6) DEFAULT NULL,
  `hora_inicio` time(6) NOT NULL,
  `observaciones` text DEFAULT NULL,
  `clase_id` bigint(20) NOT NULL,
  `rutina_id` bigint(20) DEFAULT NULL,
  `staff_responsable_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKeo1s4iwrrfq9eu03wgegshx63` (`clase_id`),
  KEY `FK8po99ycoo2kenvg1c6304mdbq` (`rutina_id`),
  KEY `FKosscg8lrc95mgvsorr3p202tm` (`staff_responsable_id`),
  CONSTRAINT `FK8po99ycoo2kenvg1c6304mdbq` FOREIGN KEY (`rutina_id`) REFERENCES `rutinas` (`id`),
  CONSTRAINT `FKeo1s4iwrrfq9eu03wgegshx63` FOREIGN KEY (`clase_id`) REFERENCES `clases` (`id`),
  CONSTRAINT `FKosscg8lrc95mgvsorr3p202tm` FOREIGN KEY (`staff_responsable_id`) REFERENCES `staff_perfiles` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=25 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `staff_perfiles`
--

DROP TABLE IF EXISTS `staff_perfiles`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `staff_perfiles` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `activo` bit(1) NOT NULL,
  `especialidad` varchar(120) DEFAULT NULL,
  `fecha_alta` date NOT NULL,
  `observaciones` text DEFAULT NULL,
  `rol_staff` enum('ADMINISTRACION','ENTRENADOR','GERENTE','RECEPCION') NOT NULL,
  `usuario_id` bigint(20) NOT NULL,
  `puede_impartir_clases` tinyint(1) NOT NULL DEFAULT 0,
  `bonus_mensual` decimal(10,2) DEFAULT NULL,
  `deducciones_mensuales` decimal(10,2) DEFAULT NULL,
  `fecha_proxima_nomina` date DEFAULT NULL,
  `nomina_automatica` bit(1) NOT NULL,
  `salario_base_mensual` decimal(10,2) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UKgo5wyati7jjildb7lht7tqlj9` (`usuario_id`),
  CONSTRAINT `FKanvl26rvprklc0x49vlikkfqr` FOREIGN KEY (`usuario_id`) REFERENCES `usuarios` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=9 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `trials`
--

DROP TABLE IF EXISTS `trials`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `trials` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `apellidos` varchar(150) DEFAULT NULL,
  `email` varchar(150) DEFAULT NULL,
  `estado` enum('ASISTIO','CANCELADO','CONVERTIDO','NO_ASISTIO','PENDIENTE') NOT NULL,
  `fecha_prueba` date NOT NULL,
  `nombre` varchar(100) NOT NULL,
  `observaciones` text DEFAULT NULL,
  `origen` varchar(120) DEFAULT NULL,
  `telefono` varchar(30) DEFAULT NULL,
  `staff_responsable_id` bigint(20) DEFAULT NULL,
  `fecha_registro` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `usuario_convertido_id` bigint(20) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `FKmon6f7v259nm8uc1llmas44bq` (`staff_responsable_id`),
  KEY `FKmmuh40gsses0b4be4i8yi96bv` (`usuario_convertido_id`),
  CONSTRAINT `FKmmuh40gsses0b4be4i8yi96bv` FOREIGN KEY (`usuario_convertido_id`) REFERENCES `usuarios` (`id`),
  CONSTRAINT `FKmon6f7v259nm8uc1llmas44bq` FOREIGN KEY (`staff_responsable_id`) REFERENCES `staff_perfiles` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=21 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `usuario_rutina`
--

DROP TABLE IF EXISTS `usuario_rutina`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `usuario_rutina` (
  `rutina_id` bigint(20) NOT NULL,
  `usuario_id` bigint(20) NOT NULL,
  PRIMARY KEY (`rutina_id`,`usuario_id`),
  KEY `FKpxw9gjuku2ugd6l3ch4idspt7` (`usuario_id`),
  CONSTRAINT `FK8ye6br7amru2ralqycha6md2w` FOREIGN KEY (`rutina_id`) REFERENCES `rutinas` (`id`),
  CONSTRAINT `FKpxw9gjuku2ugd6l3ch4idspt7` FOREIGN KEY (`usuario_id`) REFERENCES `usuarios` (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `usuarios`
--

DROP TABLE IF EXISTS `usuarios`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `usuarios` (
  `activo` bit(1) NOT NULL,
  `fecha_nacimiento` date DEFAULT NULL,
  `fecha_proximo_pago` date DEFAULT NULL,
  `fecha_registro` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `plan_id` bigint(20) DEFAULT NULL,
  `rol_id` bigint(20) DEFAULT NULL,
  `dni` varchar(20) DEFAULT NULL,
  `telefono` varchar(20) DEFAULT NULL,
  `nombre` varchar(100) NOT NULL,
  `apellidos` varchar(150) DEFAULT NULL,
  `email` varchar(150) NOT NULL,
  `direccion` varchar(255) DEFAULT NULL,
  `foto_path` varchar(255) DEFAULT NULL,
  `must_change_password` bit(1) NOT NULL,
  `password_hash` varchar(120) DEFAULT NULL,
  `username` varchar(60) DEFAULT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `UKkfsp0s1tflm1cwlj8idhqsad0` (`email`),
  UNIQUE KEY `UKm2dvbwfge291euvmk6vkkocao` (`username`),
  KEY `FKqn9tvfdrn5cocyuk109pone9j` (`plan_id`),
  KEY `FKqf5elo4jcq7qrt83oi0qmenjo` (`rol_id`),
  CONSTRAINT `FKqf5elo4jcq7qrt83oi0qmenjo` FOREIGN KEY (`rol_id`) REFERENCES `roles` (`id`),
  CONSTRAINT `FKqn9tvfdrn5cocyuk109pone9j` FOREIGN KEY (`plan_id`) REFERENCES `planes` (`id`)
) ENGINE=InnoDB AUTO_INCREMENT=167 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;

--
-- Table structure for table `ux_memory_state`
--

DROP TABLE IF EXISTS `ux_memory_state`;
/*!40101 SET @saved_cs_client     = @@character_set_client */;
/*!40101 SET character_set_client = utf8 */;
CREATE TABLE `ux_memory_state` (
  `id` bigint(20) NOT NULL AUTO_INCREMENT,
  `browser_token` varchar(80) NOT NULL,
  `access_profile` varchar(40) NOT NULL,
  `module_key` varchar(80) NOT NULL,
  `tooltip_seen` tinyint(1) NOT NULL DEFAULT 0,
  `empty_state_dismissed` tinyint(1) NOT NULL DEFAULT 0,
  `guide_step_state` varchar(40) DEFAULT NULL,
  `expanded_sections` varchar(255) DEFAULT NULL,
  `created_at` timestamp NOT NULL DEFAULT current_timestamp(),
  `updated_at` timestamp NOT NULL DEFAULT current_timestamp() ON UPDATE current_timestamp(),
  PRIMARY KEY (`id`),
  KEY `idx_ux_memory_browser_profile` (`browser_token`,`access_profile`),
  KEY `idx_ux_memory_module` (`module_key`)
) ENGINE=InnoDB AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;
/*!40101 SET character_set_client = @saved_cs_client */;
/*!40103 SET TIME_ZONE=@OLD_TIME_ZONE */;

/*!40101 SET SQL_MODE=@OLD_SQL_MODE */;
/*!40014 SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS */;
/*!40014 SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS */;
/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
/*!40111 SET SQL_NOTES=@OLD_SQL_NOTES */;

-- Dump completed on 2026-04-27 20:43:24
