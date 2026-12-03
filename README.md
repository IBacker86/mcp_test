# mcp_test
mcp_test


import feign.Logger;
import feign.codec.Decoder;
import feign.codec.ErrorDecoder;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.cloud.openfeign.support.FeignHttpMessageConverters;
import org.springframework.cloud.openfeign.support.HttpMessageConverterCustomizer;
import org.springframework.cloud.openfeign.support.SpringDecoder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class FeignConfiguration {

    @Bean
    public Logger.Level feignLoggerLevel() {
        return Logger.Level.BASIC;
    }

    /**
     * Feign decoder application configuration which accepts object provider
     * customizers and returns spring-decoder configuration.
     */
    @Bean
    public Decoder feignDecoder(ObjectProvider<HttpMessageConverterCustomizer> customizers) {
        // FeignHttpMessageConverters gestiona internamente la colección de convertidores
        // y aplica los customizers de Spring Boot 4 y de OpenFeign.
        FeignHttpMessageConverters feignConverters = new FeignHttpMessageConverters(customizers);
        
        return new SpringDecoder(() -> feignConverters);
    }

    /**
     * Returns a bean used to massage an exception into an application-specific one.
     */
    @Bean
    public ErrorDecoder generalErrorDecoder() {
        return new DefaultCustomFeignErrorDecoder();
    }
}